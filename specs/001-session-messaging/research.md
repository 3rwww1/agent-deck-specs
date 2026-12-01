# Research: Session-to-session messaging

Phase 0 of the plan. Each entry settles one technical unknown the spec leaves to the plan. Decisions about behavior stay in [`decisions.md`](../../decisions.md); this file only picks how to build them in the agent-deck code base. Paths are relative to the agent-deck repository root.

## R1. Where Messages, Tasks and their parts are stored

- **Decision**: new tables in the per-profile `state.db`, opened through `internal/statedb`. Each table gets a `const xxxSchema = "CREATE TABLE IF NOT EXISTS ..."` and a `migrateXxx(e execer)` function in its own file, called from `Migrate()`. The tables are `contexts`, `messages`, `tasks`, `task_artifacts`, `push_targets`, `push_deliveries`, `task_notifications` and `sentinel_scans` (see [`data-model.md`](data-model.md)).
- **Rationale**: Q10 and C9 put Tasks and Message records in the state database. This is how the most recent tables were added (`watcher_delivery_refusals.go`), with no bump of `SchemaVersion`. The driver is the pure Go `modernc.org/sqlite` with WAL and a 5 second busy timeout, so a CLI command, the Core daemon and the TUI can write the same file. A single-row write autocommits through `withBusyRetry`, so each write must be idempotent.
- **Writes that span tables own their transaction in `internal/statedb`.** Two new methods each run one `Begin`/`Commit` inside `withBusyRetry`, as `ReplaceScannedTriggers` does, so a busy retry replays the whole transaction, never half of it, and `internal/messaging` never holds a raw transaction:
  - `StateDB.ApplyTaskTransition(...)`: the compare-and-set state change on `state_seq`, then, only when it applied, the transition's Artifacts and history Message (`TaskTransition.Artifacts` and `TaskTransition.HistoryMessage`), its `task_notifications` rows, their `notification` Messages and the `push_deliveries` rows. A terminal move also sets a null `eta_notified_at` to the move's time, so the ETA notice is settled: sent or no longer owed. The 64 KB Task-wide inline cap, `MaxTaskInlineBytes`, is checked inside the transaction: an Artifact set that passes it returns the typed `*ArtifactsTooLargeError` and rolls back the whole transaction, the state change included, so two concurrent reports cannot both pass the cap. On a stale `state_seq` it writes nothing and reports that no row changed. It reads the Task's `push_targets` inside the transaction, so the delivery rows match the Push targets at the moment of the change. Every row it writes goes through a helper that takes an `execer` and retries nothing per statement: `insertMessage`, `insertTaskArtifact`, `insertTaskNotification` and `insertPushDelivery`. All but `insertTaskArtifact` are shared with the public `InsertMessage`, `InsertTaskNotification` and `EnsurePushDelivery`, which wrap their helper in `withBusyRetry`; the public `InsertTaskArtifact` is removed, so no Artifact is written outside a transition. The Push targets are read by `listPushTargetIDs`, a `*sql.Tx` query that reads every row before the first insert. New notification and delivery rows get `next_attempt_at` set `DeliveryLease`, 30 seconds, after the change. `UpdateTaskState` is removed, so no state change runs outside the transaction. The caller delivers only the rows this transition wrote, read by Task and seq through `ListPendingTaskNotificationsForTask(taskID, stateSeq)` and `ListPendingPushDeliveriesForTask(taskID, stateSeq)`: a fresh row sits inside its lease, so a due query would not return it.
  - `StateDB.InsertMessageWithTask(m, t, targets)`: the Context, the Message, any new Task and its `--push-cmd` Push targets, through `insertContext`, `insertMessage`, `insertTask` and `insertPushTarget` in one transaction, so a Task never exists without the Push target its Script client asked for. It checks the Message's role before the first write, and writes the Context only when the Message names one.
- **The `comms` ledger gets each send and Receipt when it is on** (FR-041). `messaging.Send` spools them through `session.SpoolCommsSend` and `session.SpoolCommsDelivery`, as `session send` does, with the Message id as the request id, so a ledger record and its `messages` row share one id. Both are no-ops with the ledger off, so `Send` adds no guard of its own. It never opens the ledger with `comms.Open`: the daemon is the ledger's only writer, so a second writer would race it.
- **Alternatives considered**:
  - The `comms` ledger, an append-only log under `<data>/comms/<profile>/`. Rejected: it is optional (`[comms] ledger = true`), and C9 needs a record whether or not it is on.
  - One JSON blob per Task. Rejected: the history query (C24) and the catch-up lists (C13) need joins on Task id and recipient.

## R2. Id format

- **Decision**: every new id is a ULID from `comms.NewID(time.Now())`, with no prefix. Message ids, Task ids, Context ids, Push target ids and delivery ids all use it.
- **Rationale**: the ULID helper already exists and is used for request ids. Its ids sort by creation time and are monotonic within one process, so history orders by `id` alone. Two processes writing in the same millisecond tie on time; either order between them is as true as the other, and a `created_at` column would tie the same way. A2A ids are opaque strings, so no prefix is required. The `t_03` in Q6 is an example, not a format.
- **Alternatives considered**: `google/uuid` (already a dependency). Rejected: random UUIDs do not sort by time.

## R3. Native intake adapters

One adapter interface per tool, in a new package `internal/intake`:

```go
type Adapter interface {
    Ready(ctx context.Context, inst *session.Instance) error        // nil once the intake accepts input
    Deliver(ctx context.Context, inst *session.Instance, text string) (Receipt, error)
}
```

| Tool | Adapter | Acceptance proof | Receipt on success |
|---|---|---|---|
| `claude` and Claude-compatible custom tools | `session.ResolveClaudeSocketTarget` plus one socket write (`internal/send/claudesocket.go`) | none: the socket never replies, so success means the bytes were written | `transport_accepted` |
| `opencode` 2 or later, gated by `SupportsOpenCodeQueue` | `Instance.QueueOpenCodePrompt` (`internal/session/opencode_queue.go`) | the reply's `data.id` starts with `msg_`, the `sessionID` matches and `delivery == "queue"` | `transport_accepted` |
| `codex` and Codex-compatible custom tools | new: `codex queue --thread <CodexSessionID> --message <text>` | exit code 0 | `transport_accepted` |

- **Decision**: `agent-deck message send` calls the adapter directly and never goes through `chooseSendTransport` or `performSend`. An `*send.Unavailable` or a `*send.CommittedError` becomes a `failed` Receipt, never a tmux fallback (Q8). Every tool not in the table, a shell session, and `pi` (C8) get no adapter, so the target publishes no Agent Card and the Message is refused.
- **Every adapter takes the per-target send lock** (`session.AcquireSendLock`) for its delivery, so a Message and a `session send` to the same session never interleave, whatever the tool.
- **The Claude target lookup moves out of `cmd/agent-deck`.** The record lookup and pane-tree choice live in `resolveClaudeSocketTargetForInstance`, in package `main`, which `internal/intake` cannot import. It moves to `internal/session` as `session.ResolveClaudeSocketTarget(inst)`, beside `ClaudeConfigDirForSend`, and `session send` calls it from there, so the two paths keep one copy (review rule 1). It cannot move to `internal/send`: it reads a `session.Instance`, and `internal/session` already imports `internal/send`, so that move would form an import cycle.
- **The opencode adapter keys on the Tool `opencode`.** `opencode2` is only a launcher label; `QueueOpenCodePrompt` checks `Tool == "opencode"` and `SupportsOpenCodeQueue` adds the version 2 check.
- **Rationale**: `performSend` falls back to tmux on `*send.Unavailable`, which is exactly what Q8 forbids, so the new path must not share that function.
- **Spike**: agent-deck has no `codex queue` code today. The spike checks that `codex queue` (present in `codex-cli` 0.172.0) delivers into a Codex TUI that is running in a pane, without `--resume`. If it does not, Codex joins the list of tools without a Native intake until an adapter works, which Q8 already covers.
- **Alternatives considered**: the opencode HTTP server called directly instead of `opencode api`. Rejected: `QueueOpenCodePrompt` already proves acceptance and fails closed.

## R4. Waiting for a Native intake after a start

- **Decision**: after `Instance.Start()`, the command polls `Adapter.Ready` every 500 ms until it returns nil or 60 seconds pass (Q24). Each adapter reads readiness:
  - Claude: a socket record whose PID is in the pane's process tree resolves.
  - opencode: the session's `OpenCodeSessionID` is known and `opencode api` answers.
  - Codex: the session's `CodexSessionID` is known.
- **Rationale**: these are the same facts the adapters check before a delivery, so "ready" means a delivery can succeed.
- **Alternatives considered**: waiting on the `session.status` event. Rejected: a pane can be `idle` before the tool's intake listens.

## R5. Push to a Client session

- **Decision**: the Client session is the session in the sender's `AGENTDECK_INSTANCE_ID`, stored on the Message record, but only when the sender's `AGENTDECK_PROFILE` equals the resolved profile (FR-002). A sender with no session id, or from another profile, is a Script client and gets no push. A push is a plain Message delivered through the R3 adapter of the Client session. It is recorded in `messages` with `kind = notification` and is never linked into a Task's history (C25).
- **The notification row is the outbox.** `Transition` writes a `pending` row in `task_notifications` for the Client session in the same transaction as the state change, through `StateDB.ApplyTaskTransition` (R1), and only writes and commits. The caller delivers after the commit: the CLI and the Core daemon job pass inline, the Claude and Codex hooks by starting the detached `deliver-pushes` child (R9). The push marks the row `delivered` on a `transport_accepted` Receipt. A crash between the commit and the push leaves the row pending, never lost.
- **Every push attempt claims its row first.** An insert sets `next_attempt_at` to 30 seconds after the write, a lease, so the Core daemon leaves a fresh row to its caller and picks up one whose caller died. An attempt claims the row with a compare-and-set on `attempts`: it bumps `attempts` and `next_attempt_at` only where `attempts` still holds the value it read. The caller, a child and the Core daemon therefore never push the same attempt twice. The start list claims its rows the same way (R6), and `push_deliveries` uses the same insert lease, with a longer claim (R9).
- **A stopped recipient session**, Client or Agent, gets no push attempt, and nothing starts it (C2). The next start's catch-up list carries the row.
- **A running Client session that refused the push** is retried by the Core daemon, on the Q21 schedule, for 24 hours (Q19: retries run only in the Core daemon). Without a Core daemon, or after 24 hours, the row waits for the next start's catch-up list; the retry that stops sets its `next_attempt_at` to NULL, so `StateDB.ListDueTaskNotifications` never returns it again.
- **A deleted Client session** gets no row.
- **A cancel also tells the Agent session** (FR-014). A move to `canceled` writes a second row in the same transaction, with `recipient_session` set to the Task's `agent_session`, and its `notification` Message. That row is pushed, retried and listed on start like the Client session's row.
- **Rationale**: `AGENTDECK_INSTANCE_ID` is the variable agent-deck already sets in every session it runs. A notification row per recipient lets the catch-up list (C13) select only terminal and interrupted states, with no need to replay the Task's history. Writing the row before the push means a refused or interrupted push is never a lost one.
- **Alternatives considered**: the existing inbox (`<agent-deck-dir>/inboxes/<parent-id>.jsonl`). Rejected: it is keyed by launch parent, not by Client, and its wake path types into the pane (`sendWakeNudgeTyped`).

## R6. Lists sent on start and restart

- **Decision**: one function, `messaging.DeliverStartLists(profile, id)`, runs after a session starts or restarts. It sends at most two Messages:
  - for an Agent session with open Tasks, one Message listing them (FR-016). A Task whose creating Message has no `transport_accepted` Receipt yet is left out: the Agent has not seen it, and `--start-if-stopped` delivers it right after the start;
  - for any recipient session with pending `task_notifications`, a Client session or an Agent session holding a cancel, one Message listing them (FR-039, FR-014). Once it is accepted, the child closes each row it claimed, one at a time, with `MarkTaskNotificationDelivered`. The store has no bulk close by recipient, because it would also close a row written or claimed after the list was built.
- **Each list is recorded.** It is a `messages` row of kind `notification`, with the Task ids in `ext_json` `aboutTasks`, so it never joins a Task's history (FR-041, C25).
- **Where it runs**: a package-level hook variable, `session.PostStartHook func(db *statedb.StateDB, profile, id string)`, that `internal/messaging` sets at init, so `session` never imports `messaging` and the `session -> messaging -> intake -> session` cycle never forms. It is called at three sites, each only for a spawn that succeeded:
  - `Instance.Start`, after its last step that can fail, the Antigravity fork in the pane, so a failed fork sends nothing;
  - `Instance.StartWithMessage`, from a deferred call guarded by a local `spawned` flag, set once the Antigravity fork block after `tmuxSession.Start` succeeds, the order `Instance.Start` uses, so a failed fork sends nothing. The defer is installed after the conductor delegation, which reaches `Instance.Start` and its own call, and after the `spawnedSince` return, so a start that lost the race to a concurrent one sends nothing. After that point only a `sendMessageWhenReady` error still fires the hook, because a session whose first message failed to send is still running. That method never calls `recoverConductorAfterSpawn` and has several success returns: a prompt embedded in the command (`promptEmbeddedInCommand`, for Codex, Antigravity and DeepSeek) never reaches `sendMessageWhenReady`, and the cross-harness switch calls it with an empty message;
  - `Instance.restart`, inside the spawn-lock defer where `recoverConductorAfterSpawn` runs, so a spawn that lost a race to a concurrent one (`errRestartLostSpawn`) sends nothing, and the winner sends the one list.
- **Each call site passes the handle and the resolved profile.** The handle is `statedb.GetGlobal()`, which the TUI and the restart commands register. The profile is `resolvedProcessProfile()`, the value `ensureProfileEnv` sets in the session through `ResolveProfileForStorage` (review rule 2). A CLI start that registered no global handle passes nil, and the hook then opens that profile's `state.db` with `statedb.Open` for its two queries and closes it before it returns. The hook logs its own errors and never fails a start.
- **Idle restarts send the lists too.** `session restart --if-idle` and the core `IfIdle` restart skip the conductor recovery turn, but FR-016 asks for the open Task list after every restart, so they send the lists like any other restart.
- **A failed harness switch can run the hook twice, and that is accepted.** In `executeClaudeCodexSwitch`, a `verifyNativeEvent` failure after a successful `StartWithMessage` rolls back with `Instance.Start`, so both starts fire the hook. A `StartWithMessage` failure also rolls back, and only the rollback start fires the hook: Codex takes the switch's prompt as a command-line argument, so `sendMessageWhenReady`, whose error would fire a hook of its own, is never reached. The Client list closes each row it claimed, so a second run finds no pending row for it and sends nothing. The Agent session's open-Task list can arrive twice, and a duplicate is harmless: it repeats facts the Agent session already holds and changes no state.
- **The hook never blocks the start and starts no goroutine.** It runs two indexed queries, one for the session's open Tasks and one for its pending notifications. With a list due, it starts a detached child, the hidden command `agent-deck messaging deliver-start-lists --profile <resolved> <id>`, with its environment built through `internal/childenv`, and returns. The child waits for the intake (R4) and claims the notification rows before it sends (R5).
- **Every detached child gets the resolved profile as `--profile`.** It never falls back to the environment's `AGENTDECK_PROFILE`, which a caller that passed `-p` does not set (review rule 2).
- **Rationale**: every start path (CLI, TUI, web, `core.sessionStart`, the registry restart) ends in those three methods, so one hook serves them all (review rule 1), and a test covers each site. An in-process goroutine would have to be joined before the CLI exits (review rule 4), which makes `session start` wait up to 60 seconds on delivery, and CLI errors leave through `exitCLI`, which calls `os.Exit` and skips any deferred join. A detached child leaves nothing to join. The startup hot path gains two indexed queries, timed before and after as upstream `AGENTS.md` asks.
- **Alternatives considered**:
  - Delivering the lists from the Core daemon. Rejected: Q20 says a Task with neither an ETA nor a Push target works without the Core daemon, and the lists belong to those Tasks too.
  - A goroutine joined at exit. Rejected for the reasons above.

## R7. Session deletion

- **Decision**: `session.SweepRemovedSession` gains the `*statedb.StateDB` handle and the `profile`, and runs the new cleanup through a hook variable, `session.RemovedSessionHook(db, profile, id)`, that `internal/messaging` sets at init, as in R6, so `session` never imports `messaging`. The hook writes through the caller's handle and never opens a second `state.db` handle. The cleanup: every open Task whose Agent session is `id` moves to `failed` with the reason `agent session deleted`, and the pending `task_notifications` rows whose recipient is `id` turn `abandoned`, with `next_attempt_at` set to NULL, and are kept.
- **Rationale**: every final delete reaches `SweepRemovedSession`. Immediate deletes (CLI, worktree finish, conductor teardown) call it through `CleanupRemovedSession(db, profile, id)`, each caller passing its `Storage.GetDB()`. Deletes that can be undone (TUI, web) reach it once final, through `Storage.FinalizeRemovedSessions` and `Storage.ReconcileRemovedSessionSweeps`, which pass the handle and profile `Storage` already holds. An undone delete therefore keeps its Tasks open.
- **The Core daemon also sweeps.** `SweepRemovedSession` is best effort, and the reconcile runs only at TUI startup, so each job pass (R8) also fails the open Tasks whose Agent session is no longer in the profile's `instances` table. It skips any id with a live `pending_delete_sweep` record, by the rule `ReconcileRemovedSessionSweeps` uses, because that delete can still be undone.
- **A delete with undo and no `pending_delete_sweep` record is refused.** Today the TUI and the web delete log a failed `MarkPendingDeleteSweep` and delete anyway, so the Core daemon sweep would fail the Tasks of a delete that can still be undone. Both now abort the delete and report the error, the TUI before `DeleteInstanceDeferredCleanup` and the web delete in `internal/ui/web_mutator.go` before `storage.DeleteInstance`, which runs that cleanup; the TUI also puts the session back in its in-memory list.
- **A session that moved to another profile is not a deleted one.** Before the sweep fails a Task whose Agent session is missing from `instances`, it looks the id up in every profile from `session.ListProfiles()`. A session found elsewhere fails the Task with the reason `agent session moved to another profile`, never `agent session deleted`.

## R8. Core daemon jobs

- **Decision**: `daemonServe` (`cmd/agent-deck/daemon_cmd.go`) starts one new goroutine, `messaging.RunJobs(ctx, db)`, after it acquires `daemon.lock`. Every 5 seconds it sends due ETA Messages and reruns due push deliveries. It also runs once right at start, which is the catch-up of Q20.
- **`daemonServe` owns the job context and joins it (review rule 4).** `srv.Serve` builds its own context, and a `daemon stop` request ends it without cancelling the signal context. So `daemonServe` derives a job context with its own cancel func, and once `srv.Serve` returns for any reason, it cancels that context and waits on a `sync.WaitGroup`.
- **The join runs before every exit call, never in a defer.** A `Serve` failure leaves through `exitCLI(1)`, which calls `os.Exit` and skips deferred calls.
- **`daemonServe` opens `state.db` itself.** It opens the database of the profile it already resolved, with `statedb.Open`, after it acquires `daemon.lock`, and closes it after the join; today it opens none.
- **Each pass** sends due ETA Messages, reruns due push deliveries, retries pending `task_notifications` for running Client sessions (R5), drains `sentinel_scans` (R10) and runs the deleted-session sweep (R7).
- **The ETA scan reads open Tasks only.** A terminal move sets a null `eta_notified_at` (R1), so the `idx_tasks_eta_due` index holds only open Tasks with an unsent ETA and stays small. `StateDB.ListDueETATasks(now)` reads it, and `StateDB.MarkETANotified(taskID, notice, at)` sets `eta_notified_at` only while it is null and, in the same transaction, writes the notice's `notification` Message and its `task_notifications` row. That row uses `state_seq = ETANoticeSeq` (-1): a real `state_seq` is never negative and a Task has one ETA, so the key never collides with a state-change row under INSERT OR IGNORE. The row then follows R5: a running Client session gets the push, a stopped one gets it in its next start list, and a refused push is retried. A Script client gets no Message, only the overdue flag (FR-025), and a deleted Client session gets no row; both still settle `eta_notified_at`.
- **Daemon check**: `agent-deck message send` and `task push add` call `daemon.Probe(paths)` and accept only `running`. `stale`, `unknown` and `absent` all refuse with the error that names `agent-deck daemon serve` (Q20).
- **Rationale**: `daemon serve` has no periodic job today. The recurring jobs in `notify-daemon` are per-host, not per-profile, and Q19 ties the jobs to the owner lock `daemon.lock`.
- **Alternatives considered**: a throttled `maybeX()` inside `TransitionDaemon.SyncOnce`. Rejected: Q19 names the Core daemon, and `notify-daemon` holds no per-profile owner lock.

## R9. Push target commands

- **Decision**: a phase 1 Push target is an argument list, run with no shell. The command gets the facts as environment variables built through `internal/childenv`: `AGENTDECK_TASK_ID`, `AGENTDECK_TASK_STATE` (the A2A enum name, such as `TASK_STATE_COMPLETED`) and `AGENTDECK_DELIVERY_ID`. It also gets the Task as A2A JSON on standard input. Exit code 0 means delivered; anything else, or no exit within 30 seconds, is a failed attempt.
- **Retry schedule** (Q21): 30 s, 1 min, 2 min, 4 min, 8 min, then every 10 min, until 24 hours after the first attempt, then `abandoned`, with `next_attempt_at` set to NULL so no due query picks the row again. The schedule is a pure function of the attempt number and the first attempt time, so a restarted Core daemon recomputes it from the stored row.
- **First attempt**: the delivery row is written in the state change's transaction, with the R5 lease, and the first attempt runs after the commit in the command that changed the Task state (Q19), over the rows that change wrote, read with `ListPendingPushDeliveriesForTask(taskID, stateSeq)`; `Transition` itself runs none. When that command is the Claude Stop hook or the Codex notify hook (R10), the attempt runs in a detached child, the hidden command `agent-deck messaging deliver-pushes --profile <resolved> --state-seq <n> <task-id>`, so a 30 second Push target never holds up the end of a turn.
- **A claim holds the row longer than a run can last.** `ClaimPushDelivery(id, seenAttempts, now)` sets `next_attempt_at` to `now` plus `PushClaimLease`, 45 seconds: the 30 second timeout plus a 15 second margin. A retry pass therefore never claims a row whose previous run can still be going, so one change never runs a Push target twice at once. The insert lease stays `DeliveryLease`, 30 seconds.
- **Rationale**: no shell means no quoting bugs and no injection from Task text. `childenv` is required by the `forbidigo` lint rule.

## R10. Completion sentinel with a Task id

- **Decision**: `ParseDoneSentinel` reads an optional `task=<id>` field, only from the text before `summary=`, so a summary that contains `task=` never names a Task. Because `summary=` runs to the end of the line, `task=` must come before it: `===AGENTDECK_DONE=== status=ok task=<id> summary=<text>`. `detectDoneSentinel` in the Claude Stop hook and `codexNotifyDoneSignal`, called from `handleCodexNotify` in `cmd/agent-deck/codex_hooks_cmd.go`, apply the reported terminal state to the Task through the same function the `task` command uses, so the first terminal report wins (Q4). `status=ok` maps to `completed` and `status=fail` to `failed`.
- **The Stop hook never waits.** It runs synchronously (asheshgoplani/agent-deck#1225), so any wait adds turn-end latency to every managed session, sentinel or not. When `detectDoneSentinel` returns pending, because Claude fired the Stop hook before it wrote the last turn, the hook writes a durable row to `sentinel_scans` with the session id, the transcript path and an `offset`, the byte just after the last main-chain user record before the scanned assistant records, and returns. A contended direct apply writes its row at the same offset. An offset at the start of that user record would make the drain read the user record first and end the turn with no sentinel.
- **A turn with no text yet is pending.** The hook scan has three results: a sentinel, a finished turn with no sentinel, and pending. Pending covers a last main-chain assistant record with no text block, such as a thinking-only tail, and a last turn with no later main-chain user record and no text yet, so the hook writes a `sentinel_scans` row instead of reading it as a turn with no sentinel. The hook reads through a new `ScanTranscriptTailForHookDone`, which scans every main-chain assistant record after the last main-chain user record, the records the drain reads from the offset, and reports that offset. The Transition daemon rescan moves to it too, since it has the same bug and already retries a pending result on its next poll. The conditional archive check keeps `ScanTranscriptTailForDone`, because it refuses on both a missing sentinel and a pending scan.
- **The hook path resolves the profile from the session.** The Claude and Codex hooks call `session.ResolveProfileForStorage("")`, which reads the `AGENTDECK_PROFILE` that `ensureProfileEnv` set in the session, and pass the result on as `--profile` (review rule 2).
- **Pushes from a hook-applied state run detached.** The hook starts `agent-deck messaging deliver-pushes --profile <resolved> --state-seq <n> <task-id>`, with the seq its apply returned, and returns; that child sends the Client session's push Message and runs the Push targets, so neither a busy intake nor a slow Push target delays the turn.
- **Pending scans are drained by two readers**, through one shared per-row function with no freshness window:
  - the session's next lifecycle hook run, after its `PreToolUse` early return, which drains only that session's rows through `StateDB.ListPendingSentinelScansFor(sessionID)`;
  - the Core daemon job loop, which drains every session's rows through `StateDB.ListPendingSentinelScans()`.
- **`notify-daemon` drains nothing.** It runs once per host, not per profile (R8), so it holds no profile's `state.db`.
- **A row turns `done` once a scan is no longer pending**, whether or not it found a sentinel. A row still pending 24 hours after its `created_at` turns `done` too, so a transcript that never grows stops costing a read on every pass. With no daemon running, the session's next hook still drains it.
- **The hook opens `state.db` only when it has work.** A Claude Stop hook opens it when its scan found a sentinel with `task=` or is pending, and a Codex notify hook when its sentinel carries `task=`. Any other lifecycle hook opens it only when the session's marker file `<hooks dir>/<instance-id>.sentinel-pending`, beside the status file, exists. The writer inserts the `sentinel_scans` row, then writes the marker. The hook drain removes the marker, then lists the session's rows, and writes it again when a row is still pending or when opening `state.db`, the list or any row fails, so a row is never left without a marker except by a crash between the two writes, which the Core daemon drains. Every other hook run adds one `stat` and opens no database. `hookArtifactID` in `internal/session/hook_cleanup.go` knows the `.sentinel-pending` suffix, so the hook cleanup removes a deleted session's marker.
- **The drain scans forward from `offset`.** `ScanTranscriptFromOffsetForDone(path, offset)` reads every main-chain assistant record from `offset` up to the next main-chain user record, which is the rest of the turn that fired the hook. A sentinel in any of them applies, so an assistant turn Claude splits into several records is still read whole. A user record first means the turn ended with no sentinel, and the scan is done; reaching the end of the file with neither is still pending. Any main-chain user record marks a later turn, a tool result included, because the Stop hook fires only after the turn's last tool result. A tail scan reads the latest turn instead, so once turn N+1 lands before the drain runs, it would credit turn N+1's sentinel, or its absence, to turn N.
- **Rationale**: the hooks run in the reporting session's own process, so in the common case the Task changes with no daemon running. The row survives what the existing pending path does not: `statusFile.TranscriptPath` is overwritten by the session's next hook, and the daemon rescan honors it only within the 45 second `hookFreshWindow`.
- **Alternatives considered**:
  - A bounded re-read loop in the Stop hook. Rejected: it adds latency to every turn whose last write is late.
  - The existing status-file pending path. Rejected: it loses the report on the next hook or after 45 seconds.
  - Applying it in `transition_daemon_turns.go`. Rejected: that path runs only when `notify-daemon` runs.

## R11. Agent Card build

- **Decision**: a new function, `cards.Build(inst, defs)`, finds the definition whose Post has `spec.runtime.adoptedSessionId` equal to the session id, over `agents.LoadAll`.
  - **A Definition with a `LoadError` is still matched.** `agents.Load` fails the whole definition when `role/role.yaml` does not parse, so `Post` is nil. `cards.Build` re-reads that definition's `agent.yaml` with `agents.ParsePost`, or failing that decodes only `spec.runtime.adoptedSessionId`.
  - With a loaded Role: name from `role.metadata.name`, description and the one skill from `role.spec.description`. A blank description returns the error that names `spec.description` (C14).
  - A matched Definition with a `LoadError`: an error naming the file; `session cards` leaves the session out (C23).
  - A Post whose `spec.role` names a Role that is not loaded, such as an external role path: an error naming that Role, never a title card, because the Role exists (C14).
  - A Post with no `spec.role`, or no Post at all: name from the session title, description and skill from the title and tool (C5).
  - No adapter in R3: no card.
- **Card shape**: the phase 1 fields of A2A `AgentCard` in proto3 JSON (`name`, `description`, `version`, `capabilities`, `defaultInputModes`, `defaultOutputModes`, `skills`), see [`contracts/a2a-shapes.md`](contracts/a2a-shapes.md). Phase 2 adds `supportedInterfaces`, `securitySchemes` and `securityRequirements` and sets `capabilities`; the name, descriptions and skill never change (Q14).
- **Gotcha**: an `agent.yaml` that is not YAML at all names no session, so it cannot be matched. The builder logs `card_definition_unreadable` with the file, once per file per command rather than once per session, and the session keeps its title card.
- **Rationale**: Q13 and C5 fix the inputs; one builder serves `session card`, `session cards`, the `message send` target check (C22) and later the A2A server.

## R12. Events

- **Decision**: two new event kinds on the existing bus, written with `Bus.Commit` (synchronous, flushed to disk) because they are history:
  - `session.started_by_message`, keyed by the started session, with `{sender_session_id, message_id, task_id}` (C7).
  - `task.state`, keyed by the Agent session, with `{task_id, state, previous_state}`.
- Both are documented in `docs/events.md`. `task wait` follows `task.state` and re-reads the Task from `state.db` on each frame and every 2 seconds, because `Bus.Publish` may drop frames.

## R13. Command names

- **Decision**: keep the names of Q22: a new top-level `message` command (`message send`) and a new top-level `task` command. `session card` and `session cards` are new `session` subcommands.
- **Clash**: `msg` already exists as the `comms` ledger reader. `message` and `msg` stay distinct, and the help text of each names the other.
- **Alternatives considered**: `agent-deck a2a send`. Rejected: Q22 already proposed the names, and A2A is the wire format, not the user's verb.

## R14. Logging

- **Decision**: a new component constant, `CompMessaging = "messaging"`, in `internal/logging/logger.go`. Event names are snake_case: `push_attempt_failed`, `push_abandoned`, `eta_message_sent`, `intake_not_ready`, `notification_retry_failed`, `notification_retry_stopped`, `card_definition_unreadable`, `sentinel_drain_failed` and `delivery_child_start_failed`, the last for a detached child that did not start.

## R15. Tests

- **Decision**: every Go test runs in a container, through `make verify-docker` or `self-check.sh` with `FULL_TESTS=1`, never on a host. Storage tests use the `newTestDB(t)` helper. End-to-end tests start real tmux sessions in the container, with fake tool binaries that implement each Native intake (a Claude socket server, an `opencode api` stub, a `codex queue` stub), so no test runs a real model CLI.
- **Rationale**: upstream `AGENTS.md` bans `go test` on a host and running real agent CLIs against a real config.

## R16. Phase 2 spikes

These stay open until phase 2 design and do not block phase 1:

- **A2A conformance kit with a path base address** (Q17): run `a2aproject/a2a-tck` with `--sut-host http://127.0.0.1:<port>/a2a/<session-id>/`. If it fails, CI gives the test session its own port.
- **gRPC on the `agent-deck web` port without TLS** (Q16): check that the current `net/http` server can serve HTTP/2 cleartext next to HTTP/1.1, or whether the listener needs a connection multiplexer.
- **C11, C15 and C19** stay open in `decisions.md`.
