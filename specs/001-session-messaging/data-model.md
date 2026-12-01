# Data model: Session-to-session messaging

Phase 1 of the plan. Every table lives in the per-profile `state.db` (R1 in [`research.md`](research.md)). Every id is a ULID (R2). Timestamps are Unix milliseconds in `INTEGER` columns in all eight tables. Most existing tables store seconds; milliseconds are chosen on purpose, so two Messages sent in the same second still show distinct times. Nothing here is ever deleted (FR-030, FR-041). Those requirements cover Messages and Tasks; `sentinel_scans` is kept too in phase 1, at one small row per Stop hook that fired before Claude wrote its turn, and a later prune of its `done` rows would change no behavior.

> **Note**
> The `FK` marks below are logical links, not SQL `REFERENCES` clauses. An empty string means no link, and Go checks each link before it writes, as the other `state.db` tables do.

## Entities

```mermaid
erDiagram
    contexts ||--o{ messages : groups
    contexts ||--o{ tasks : groups
    messages ||--o| tasks : creates
    tasks ||--o{ messages : "history (task_id)"
    tasks ||--o{ task_artifacts : holds
    tasks ||--o{ push_targets : has
    push_targets ||--o{ push_deliveries : runs
    tasks ||--o{ task_notifications : queues
    messages ||--o| task_notifications : "pushed as"

    contexts {
        text id PK
        integer created_at
    }
    messages {
        text id PK
        text kind
        text role
        text from_session
        text to_session
        text task_id FK
        text context_id FK
        text text
        text ext_json
        text receipt
        text receipt_detail
        integer created_at
        integer updated_at
    }
    tasks {
        text id PK
        text context_id FK
        text state
        integer state_seq
        text state_reason
        text created_by_message_id FK
        text agent_session
        text client_session
        integer eta
        integer eta_notified_at
        integer created_at
        integer updated_at
    }
    task_artifacts {
        text id PK
        text task_id FK
        text name
        text parts_json
        integer inline_bytes
        integer created_at
    }
    push_targets {
        text id PK
        text task_id FK
        text argv_json
        integer created_at
    }
    push_deliveries {
        text id PK
        text push_target_id FK
        integer state_seq
        text task_state
        text status
        integer attempts
        integer first_attempt_at
        integer next_attempt_at
        text last_error
    }
    task_notifications {
        text task_id PK, FK
        text recipient_session PK
        integer state_seq PK
        text message_id FK
        text task_state
        text status
        integer attempts
        integer next_attempt_at
        integer created_at
    }
    sentinel_scans {
        text session_id PK
        text transcript_path PK
        integer offset PK
        text status
        integer created_at
        integer updated_at
    }
```

## Tables

### `contexts`

- **One row per Context id agent-deck issued** (FR-018). A Message naming an id not in this table is refused with `CONTEXT_UNKNOWN`.
- **A Message gets its Context in this order:** the `--context` it names, else the Context of the Task it names, else a new row (FR-043).

### `messages`

- **One row per Message, plain sends included** (FR-041).
- **`kind`** is `message` for a Message a session sent, or `notification` for a Message agent-deck sent about a Task (FR-020). A notification row never has `task_id` set, so it never joins a Task's history (C25); the Task it is about is in `ext_json`. Every Message agent-deck sends about Tasks is such a row: the state-change notices, the ETA Message and each start list (FR-041).
- **`role`** is `user` or `agent`, set when the row is written. The question of `task input-required --message` is `agent`; every other Message is `user`. Any session may run `task input-required` (C1), so the role cannot be derived from the sender later.
- **`from_session`** is the sender's `AGENTDECK_INSTANCE_ID`, or empty for a Script client (R5). For a notification it is empty.
- **`task_id`** is set only when the sender named a Task (FR-043). The Message that creates a Task keeps `task_id` empty; the link runs the other way, through `tasks.created_by_message_id` (C16, C24). A reply keeps `task_id` even when its delivery fails: it stays in the history with its `failed` Receipt, and the Task stays `input_required` (FR-041).
- **`ext_json`** holds the agent-deck extension: `expectsResult`, `eta`, and for a notification `aboutTask`, or `aboutTasks` for a start list. The start-if-stopped flag is a CLI flag only and is not stored (C15 stays open).
- **`receipt`** holds the latest delivery attempt's Receipt state, using the existing `comms` names (`durable`, `attempted`, `transport_accepted`, `failed`, `unknown`). `receipt_detail` holds the reason on `failed`.
- **History is ordered by `id`.** The ULID helper is monotonic within one process (R2), and `created_at` would tie the same way across processes.
- **Indexes**: `(task_id, id)` for history, `(to_session, id)` and `(from_session, id)` for per-session reads.

### `tasks`

- **One row per Task** (FR-029). `state` uses the A2A names in snake case: `submitted`, `working`, `input_required`, `completed`, `failed`, `canceled`, `rejected`, `auth_required`.
- **`state_reason`** holds why the Task reached its state, when a reason exists: the `task fail --reason` text, the sentinel's `summary=` text, or the reason of a failure that agent-deck caused: `agent session deleted` (FR-016), `agent session moved to another profile` (R7), `agent session did not start` (FR-008), `delivery failed: <receipt detail>`.
- **`created_by_message_id`** is set once, on insert, and never updated (C24).
- **`state_seq`** starts at 0 and grows by one on every state change. Notification and delivery rows key on it, so a Task that reaches `input_required` twice gets two of each.
- **Every state change is a compare-and-set on `state_seq`** (`WHERE id = ? AND state_seq = ?`), run by `StateDB.ApplyTaskTransition` with the seq `Transition` read (R1). Only when the compare-and-set applies does the same transaction write the transition's Artifacts (`TaskTransition.Artifacts`) and its history Message (`TaskTransition.HistoryMessage`, the question of `task input-required --message`), so a losing report attaches nothing and a refused move writes no Message. When no row changed, `Transition` reads the Task again: a terminal Task gives `TASK_TERMINAL`, any other state is checked against the move and retried, at most 5 times. Past that cap `Transition` returns the typed `TransitionContendedError` naming the Task. A caller that passes an expected seq (`opts.ExpectSeq`, a `*int64`, so seq 0 counts) gets no retry: `Transition` applies the move only on that seq, and on any other seq returns the current Task with no write and no `TASK_CONTENDED`. The reply path and the failed-delivery move of `message send` use it, so neither overrides a state the Agent session reported in between. The `task` subcommands print it as `TASK_CONTENDED`; the sentinel drain and the Core daemon passes leave their row pending for the next pass. The sentinel drain marks its row `done` only after the apply, so a contended row is still `pending`.
- **`agent_session`** is the target of the creating Message; **`client_session`** is its `from_session`, empty for a Script client.
- **`eta`** is optional. `eta_notified_at` is set once the ETA notice is settled: sent, or no longer owed. `StateDB.MarkETANotified` sets it when the Core daemon writes the ETA Message, so it is sent once (FR-025), and `ApplyTaskTransition` sets it to the move's time on a terminal move when it is null, so a Task that ends before its ETA gets no ETA Message and leaves the ETA index.
- **Indexes**: `(agent_session, state)` for the restart list, `(client_session)`, and `(eta)` where `eta_notified_at IS NULL` for the Core daemon scan, `StateDB.ListDueETATasks(now)`, which therefore holds only open Tasks.

### `task_artifacts`

- **One row per Artifact.** `parts_json` holds A2A `Part` objects; a file part holds only a `url` with a `file://` or `https` scheme (FR-019).
- **`inline_bytes`** is the UTF-8 size of the text and data parts. `ApplyTaskTransition` sums the Task's `inline_bytes` inside its transaction and refuses an Artifact set that exceeds `MaxTaskInlineBytes` (64 KB) with the typed `*ArtifactsTooLargeError`, rolling back the whole transition (FR-019); the `task` command prints it as `ARTIFACTS_TOO_LARGE`. No Artifact is written outside a transition.

### `push_targets`

- **One row per Push target command a Script client registered** (FR-021). `argv_json` is a JSON array of strings, run with no shell (R9). `InsertMessageWithTask(m, t, targets)` writes a `--push-cmd` target with its Task, and `StateDB.AddPushTarget(p, seenSeq)` writes a `task push add` target only while the Task's `state_seq` still equals `seenSeq`, so a target never lands after a terminal move it missed. A target fires from the next state change on and gets no delivery for the state the Task is already in.

### `push_deliveries`

- **One row per Push target per state change that triggers a push**, unique on `(push_target_id, state_seq)`, so its `id` is the delivery id reused on every retry of that change (FR-022). `task_state` records which state it reports.
- **`status`**: `pending`, `delivered` or `abandoned`. `next_attempt_at` follows the R9 schedule; `first_attempt_at` is set when the row is inserted, in the state change's transaction, and the 24 hour window runs from that insert. `abandoned` is set 24 hours after `first_attempt_at` (FR-024), with `next_attempt_at` set to NULL through `StateDB.RecordPushResult` with a zero next time.
- **`StateDB.EnsurePushDelivery` writes the row once per `(push_target_id, state_seq)`** and reports whether it wrote one. Its SQL lives in `insertPushDelivery`, a helper that takes an `execer`, which `ApplyTaskTransition` calls inside its transaction after reading the Task's Push targets with `listPushTargetIDs`, a `*sql.Tx` query that reads every row before the first insert, and the public method wraps that helper in `withBusyRetry`; `StateDB.ListDuePushDeliveries` returns the pending rows whose `next_attempt_at` has passed, for the Core daemon retry, and `StateDB.ListPendingPushDeliveriesForTask(taskID, stateSeq)` returns the pending rows one state change wrote, inside their lease or not, for the command that made the change.
- **An insert sets `next_attempt_at` 30 seconds (`DeliveryLease`) out as a lease, and every attempt claims the row** with a compare-and-set on `attempts` (`StateDB.ClaimPushDelivery`), as for `task_notifications` (R5). The claim sets `next_attempt_at` `PushClaimLease`, 45 seconds, out: the 30 second push timeout plus a 15 second margin, so no retry claims a row while a run can still be going (R9). `StateDB.RecordPushResult` writes the outcome only while `attempts` still equals the claim.
- **Index**: `(status, next_attempt_at)` for the Core daemon retry.

### `task_notifications`

- **One row per state change a Client session must hear about** (FR-039), written in the transaction that changes the state (R5). It is the outbox: the push runs after the commit, so a crash in between leaves the row pending, never lost. A move to `canceled` also writes a row whose `recipient_session` is the Task's `agent_session`, so the Agent session hears of the cancel through the same outbox (FR-014, R5). When `client_session` equals `agent_session`, the two rows share a key, so one row and one `notification` Message serve both, carrying the cancel text written for the Agent session: `Transition` passes that notice first, and the store keeps the first notice for a recipient.
- **The key is `(task_id, recipient_session, state_seq)`,** so a repeated write is a no-op under `withBusyRetry`, and a state reached twice gets two rows. The ETA row uses `state_seq = ETANoticeSeq` (-1), which no state change reaches, so it never collides with a state-change row (R8). A `working` state never gets a row. The insert SQL lives in `insertTaskNotification`, a helper that takes an `execer`, shared by `ApplyTaskTransition` and `StateDB.InsertTaskNotification`. `ApplyTaskTransition` writes a row only for a recipient still in the `instances` table or inside its delete undo window (a `pending_delete_sweep:<id>` metadata row), both read in its transaction, so a deleted Client session gets no row and an undone delete loses no notice (R5). The write checks only that the record exists, never its owner: `statedb` cannot import the owner check in `session`, so a record a crashed TUI left behind still lets a row through, and the Core daemon's deleted-session sweep closes that row (R7).
- **`message_id`** is the `notification` Message written with the row, so every retry resends the same Message id and the Client session can drop a repeat.
- **`status`**: `pending` until a push or a catch-up list is accepted by the session's Native intake, then `delivered`. A row whose recipient session is deleted turns `abandoned`, with `next_attempt_at` set to NULL, through `StateDB.AbandonTaskNotificationsFor(recipient)`, which changes rows only while no `instances` row has the recipient's id, so no retry or list picks it up and the row is kept. An ETA row turns `abandoned` too when it is parked or reaches the 24 hour stop, because no list carries it (R8). So does a row whose recipient a Core daemon pass finds neither in `instances` nor backed by a live `pending_delete_sweep` record, one whose owner is this process or still running (`pendingSweepOwnerRunning`), both read in one snapshot through `StateDB.RecipientPresence` and judged by `session.RecipientDeleted`: the deleted-session sweep finds that row even once parked, through `StateDB.ListPendingNotificationRecipients()`, since a parked row is never due (R5, R7).
- **`attempts` and `next_attempt_at`** drive the Core daemon retry of a running Client session that refused the push, on the R9 schedule. Retries stop 24 hours after `created_at`: the last retry sets `next_attempt_at` to NULL, so `StateDB.ListDueTaskNotifications` drops the row, and it stays `pending` for the next start's catch-up list. A Core daemon pass that finds the recipient stopped parks the row the same way, and the catch-up list reads pending rows whatever their `next_attempt_at`.
- **`StateDB.RecordTaskNotificationResult(taskID, recipient, stateSeq, seenAttempts, status, next)` writes every outcome but a delivery.** It sets `status` and `next_attempt_at`, NULL for a zero next time, only while the row is `pending` and `attempts` equals `seenAttempts`; `RecordPushResult` checks `attempts` alone. A refused push writes the next R9 time; a park and the retry that stops write `pending` with no next time; an ETA row that is parked, reaches the 24 hour stop or belongs to a Task already terminal writes `abandoned` with no next time (R5, R8). A recipient that `session.RecipientDeleted` reports deleted is closed through `StateDB.AbandonTaskNotificationsFor` instead, every pending row at once, never one row at a time (R5).
- **An insert sets `next_attempt_at` 30 seconds (`DeliveryLease`) after `created_at`, a lease,** so the Core daemon leaves a fresh row to its caller (R5). The caller reaches its own fresh rows through `StateDB.ListPendingTaskNotificationsForTask(taskID, stateSeq)`, which ignores the lease. An attempt or a catch-up list claims the row with a compare-and-set on `attempts` (`StateDB.ClaimTaskNotification`), so no two of them push the same attempt, and `StateDB.MarkTaskNotificationDelivered` closes it. It changes only a `pending` row, so a push that lands after its row was abandoned leaves the row `abandoned`.
- **Rows close one at a time.** The catch-up list closes only the rows it claimed, each with `MarkTaskNotificationDelivered`. The store has no bulk close by recipient (no `MarkTaskNotificationsDelivered`), because it would also close a row written or claimed after the list was built (R6).
- **Indexes**: `(recipient_session, status)` for the catch-up list, `(status, next_attempt_at)` for the Core daemon retry and for `ListPendingNotificationRecipients` in the deleted-session sweep.

### `sentinel_scans`

- **One row per transcript read the Stop hook could not finish** (R10): Claude fired the hook before it wrote the last turn. The key is `(session_id, transcript_path, offset)`, so a repeated write is a no-op.
- **`offset`** is the byte just after the last main-chain user record before the assistant records the hook scanned, which `ScanTranscriptTailForHookDone` reports; a pending scan and a contended direct apply both use it. An offset at the start of that user record would make the drain read the user record first and end the turn with no sentinel. The drain reads every main-chain assistant record from it up to the next main-chain user record (R10), so it reads the turn that fired the hook even when a later turn has landed.
- **`status`**: `pending` until a later scan is no longer pending, then `done`, whether or not it found a sentinel. A row still pending 24 hours after `created_at` turns `done`. A drain applies a row's result before it marks the row `done`, and leaves it `pending` when the apply contends. Two drains may both apply one row: the compare-and-set gives the second `TASK_TERMINAL`, which also marks the row `done`.
- **Readers**: the session's next lifecycle hook run, for that session only through `StateDB.ListPendingSentinelScansFor`, and the Core daemon job loop, for every session through `StateDB.ListPendingSentinelScans`, through one shared per-row function with no freshness window. The primary key serves the per-session read.
- **Index**: `(status, created_at)` for the pending scans.

## Task states

```mermaid
stateDiagram-v2
    [*] --> submitted: message send --expect-result
    submitted --> working: task working
    submitted --> input_required: task input-required
    working --> input_required: task input-required
    input_required --> working: reply naming the Task (FR-015) or task working (FR-011)
    submitted --> completed
    working --> completed
    input_required --> completed
    submitted --> failed
    working --> failed
    input_required --> failed
    submitted --> canceled
    working --> canceled
    input_required --> canceled
    completed --> [*]
    failed --> [*]
    canceled --> [*]
```

- **Terminal states are final** (FR-013). A move out of `completed`, `failed`, `canceled` or `rejected` is refused with `TASK_TERMINAL`, and a second terminal report changes nothing. Two terminal reports that read the same `state_seq` race on the compare-and-set: one applies and writes one set of notification rows, and the other gets `TASK_TERMINAL`.
- **A reply to `submitted` or `working` changes no state** (FR-043). Only a reply to `input_required` moves the Task, back to `working`.
- **A move the diagram lacks is refused with `INVALID_INPUT`** and changes nothing, except `task working` on a `working` Task, which succeeds with no change and no new `state_seq`, as a reply to `working` does.
- **No timer moves a state** (FR-017). Overdue is computed on read: `eta` is set, `eta` is in the past, and the state is not terminal.
- **`rejected` and `auth_required` exist for A2A** but no phase 1 command reaches them. "Interrupted" means `input_required` or `auth_required`.

### What each change triggers

| Change | Client session running | Client session stopped | Script client |
|---|---|---|---|
| to `working` | nothing | nothing | nothing |
| to an interrupted state | `task_notifications` row, then a push Message | `task_notifications` row | `push_deliveries` row, then the Push target runs |
| to a terminal state | `task_notifications` row, then a push Message | `task_notifications` row | `push_deliveries` row, then the Push target runs |
| to `canceled` | as terminal, plus a `task_notifications` row for the Agent session and its push Message (FR-014) | same | same |

## Validation rules

- **Text over 64 KB UTF-8 is refused** with `MESSAGE_TOO_LARGE` and the hint to send a file path (FR-007).
- **A Message naming a Task and setting an ETA or a Push target is refused** before any other check that touches state (FR-043, C20, C26).
- **A Message naming no Task and setting an ETA or a Push target without the expects-result flag is refused** with an error naming `--expect-result` (FR-044).
- **A Context id that differs from the named Task's Context is refused** (FR-043).
- **A reply sent to a session other than the named Task's Agent session is refused** with `INVALID_INPUT` (FR-043).
- **A target with no Native intake, a shell, a pi session or a Role with a blank `spec.description` is refused** before any Task is created (FR-005, FR-042).
