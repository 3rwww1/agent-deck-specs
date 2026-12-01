# Data model: Session-to-session messaging

Phase 1 of the plan. Every table lives in the per-profile `state.db` (R1 in [`research.md`](research.md)). Every id is a ULID (R2). Timestamps are Unix milliseconds in `INTEGER` columns in all eight tables. Most existing tables store seconds; milliseconds are chosen on purpose, so two Messages sent in the same second still show distinct times. Nothing here is ever deleted (FR-030, FR-041).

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
- **`kind`** is `message` for a Message a session sent, or `notification` for a Message agent-deck sent about a Task (FR-020). A notification row never has `task_id` set, so it never joins a Task's history (C25); the Task it is about is in `ext_json`.
- **`role`** is `user` or `agent`, set when the row is written. The question of `task input-required --message` is `agent`; every other Message is `user`. Any session may run `task input-required` (C1), so the role cannot be derived from the sender later.
- **`from_session`** is the sender's `AGENTDECK_INSTANCE_ID`, or empty for a Script client (R5). For a notification it is empty.
- **`task_id`** is set only when the sender named a Task (FR-043). The Message that creates a Task keeps `task_id` empty; the link runs the other way, through `tasks.created_by_message_id` (C16, C24).
- **`ext_json`** holds the agent-deck extension: `expectsResult`, `eta`, and for a notification `aboutTask`. The start-if-stopped flag is a CLI flag only and is not stored (C15 stays open).
- **`receipt`** holds the latest delivery attempt's Receipt state, using the existing `comms` names (`durable`, `attempted`, `transport_accepted`, `failed`, `unknown`). `receipt_detail` holds the reason on `failed`.
- **History is ordered by `id`.** The ULID helper is monotonic within one process (R2), and `created_at` would tie the same way across processes.
- **Indexes**: `(task_id, id)` for history, `(to_session, id)` and `(from_session, id)` for per-session reads.

### `tasks`

- **One row per Task** (FR-029). `state` uses the A2A names in snake case: `submitted`, `working`, `input_required`, `completed`, `failed`, `canceled`, `rejected`, `auth_required`.
- **`state_reason`** holds why the Task reached its state, when a reason exists: the `task fail --reason` text, the sentinel's `summary=` text, or the reason of a failure that agent-deck caused: `agent session deleted` (FR-016), `agent session moved to another profile` (R7), `agent session did not start` (FR-008), `delivery failed: <receipt detail>`.
- **`created_by_message_id`** is set once, on insert, and never updated (C24).
- **`state_seq`** starts at 0 and grows by one on every state change. Notification and delivery rows key on it, so a Task that reaches `input_required` twice gets two of each.
- **Every state change is a compare-and-set on `state_seq`** (`WHERE id = ? AND state_seq = ?`), run by `StateDB.ApplyTaskTransition` with the seq `Transition` read (R1). When no row changed, `Transition` reads the Task again: a terminal Task gives `TASK_TERMINAL`, any other state is checked against the move and retried, at most 5 times. Past that cap `Transition` returns the typed `TransitionContendedError` naming the Task. The `task` subcommands print it as `TASK_CONTENDED`; the sentinel drain and the Core daemon passes leave their row pending for the next pass. The sentinel drain marks its row `done` only after the apply, so a contended row is still `pending`.
- **`agent_session`** is the target of the creating Message; **`client_session`** is its `from_session`, empty for a Script client.
- **`eta`** is optional. `eta_notified_at` is set when the Core daemon sends the ETA Message, so it is sent once (FR-025).
- **Indexes**: `(agent_session, state)` for the restart list, `(client_session)`, and `(eta)` where `eta_notified_at IS NULL` for the Core daemon scan.

### `task_artifacts`

- **One row per Artifact.** `parts_json` holds A2A `Part` objects; a file part holds only a `url` with a `file://` or `https` scheme (FR-019).
- **`inline_bytes`** is the UTF-8 size of the text and data parts. An insert that makes the Task's sum pass 64 KB is refused (FR-019).

### `push_targets`

- **One row per Push target command a Script client registered** (FR-021). `argv_json` is a JSON array of strings, run with no shell (R9).

### `push_deliveries`

- **One row per Push target per state change that triggers a push**, unique on `(push_target_id, state_seq)`, so its `id` is the delivery id reused on every retry of that change (FR-022). `task_state` records which state it reports.
- **`status`**: `pending`, `delivered` or `abandoned`. `next_attempt_at` follows the R9 schedule; `first_attempt_at` is set when the row is inserted, in the state change's transaction, and the 24 hour window runs from that insert. `abandoned` is set 24 hours after `first_attempt_at` (FR-024), with `next_attempt_at` set to NULL through `StateDB.RecordPushResult` with a zero next time.
- **`StateDB.EnsurePushDelivery` writes the row once per `(push_target_id, state_seq)`** and reports whether it wrote one. Its SQL lives in `insertPushDelivery`, a helper that takes an `execer`, which `ApplyTaskTransition` calls inside its transaction after reading the Task's Push targets with `listPushTargetIDs`, a `*sql.Tx` query that reads every row before the first insert, and the public method wraps that helper in `withBusyRetry`; `StateDB.ListDuePushDeliveries` returns the pending rows whose `next_attempt_at` has passed.
- **An insert sets `next_attempt_at` 30 seconds (`DeliveryLease`) out as a lease, and every attempt claims the row** with a compare-and-set on `attempts` (`StateDB.ClaimPushDelivery`), as for `task_notifications` (R5). `StateDB.RecordPushResult` writes the outcome only while `attempts` still equals the claim.
- **Index**: `(status, next_attempt_at)` for the Core daemon retry.

### `task_notifications`

- **One row per state change a Client session must hear about** (FR-039), written in the transaction that changes the state (R5). It is the outbox: the push runs after the commit, so a crash in between leaves the row pending, never lost. A move to `canceled` also writes a row whose `recipient_session` is the Task's `agent_session`, so the Agent session hears of the cancel through the same outbox (FR-014, R5). When `client_session` equals `agent_session`, the two rows share a key, so one row and one `notification` Message serve both, carrying the cancel text written for the Agent session: `Transition` passes that notice first, and the store keeps the first notice for a recipient.
- **The key is `(task_id, recipient_session, state_seq)`,** so a repeated write is a no-op under `withBusyRetry`, and a state reached twice gets two rows. A `working` state never gets a row. The insert SQL lives in `insertTaskNotification`, a helper that takes an `execer`, shared by `ApplyTaskTransition` and `StateDB.InsertTaskNotification`.
- **`message_id`** is the `notification` Message written with the row, so every retry resends the same Message id and the Client session can drop a repeat.
- **`status`**: `pending` until a push or a catch-up list is accepted by the session's Native intake, then `delivered`. A row whose recipient session is deleted turns `abandoned`, with `next_attempt_at` set to NULL, through `StateDB.AbandonTaskNotificationsFor(recipient)`, so no retry or list picks it up and the row is kept.
- **`attempts` and `next_attempt_at`** drive the Core daemon retry of a running Client session that refused the push, on the R9 schedule. Retries stop 24 hours after `created_at`: the last retry sets `next_attempt_at` to NULL, so `StateDB.ListDueTaskNotifications` drops the row, and it stays `pending` for the next start's catch-up list.
- **An insert sets `next_attempt_at` 30 seconds (`DeliveryLease`) after `created_at`, a lease,** so the Core daemon leaves a fresh row to its caller (R5). An attempt or a catch-up list claims the row with a compare-and-set on `attempts` (`StateDB.ClaimTaskNotification`), so no two of them push the same attempt, and `StateDB.MarkTaskNotificationDelivered` closes it.
- **Rows close one at a time.** The catch-up list closes only the rows it claimed, each with `MarkTaskNotificationDelivered`. The store has no bulk close by recipient (no `MarkTaskNotificationsDelivered`), because it would also close a row written or claimed after the list was built (R6).
- **Indexes**: `(recipient_session, status)` for the catch-up list, `(status, next_attempt_at)` for the Core daemon retry.

### `sentinel_scans`

- **One row per transcript read the Stop hook could not finish** (R10): Claude fired the hook before it wrote the last turn. The key is `(session_id, transcript_path, offset)`, so a repeated write is a no-op.
- **`offset`** is the transcript's size in bytes when the Stop hook fired. The drain reads every main-chain assistant record from it up to the next main-chain user record (R10), so it reads the turn that fired the hook even when a later turn has landed.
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
    input_required --> working: reply naming the Task (FR-015) or task working (FR-020)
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
