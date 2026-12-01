# Tasks: Session-to-session messaging

**Input**: design documents in `specs/001-session-messaging/`: [`plan.md`](plan.md), [`spec.md`](spec.md), [`research.md`](research.md), [`data-model.md`](data-model.md), [`contracts/cli.md`](contracts/cli.md), [`contracts/a2a-shapes.md`](contracts/a2a-shapes.md), [`quickstart.md`](quickstart.md).

**Scope**: phase 1 only, user stories 1 to 5. Stories 6 and 7 are phase 2 and get their own task list once the phase 2 design lands (R16).

**Tests**: required. The upstream `AGENTS.md` asks for a failing test first and a revert-check, so every story phase starts with its tests, and each test must fail before its implementation task starts. Every test runs in a container through `make verify-docker` or `self-check.sh` with `FULL_TESTS=1`, never on a host (R15).

**Paths** are relative to the agent-deck repository root.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: can run in parallel, because it touches different files and depends on no open task.
- **[Story]**: the user story the task serves (US1 to US5).
- **Field citations** such as `data-model.md` `tasks.state` point at the canonical constraint, so tasks never restate it.

## Phase 1: Setup

**Purpose**: shared names every later phase uses.

- [x] T001 Add the `CompMessaging = "messaging"` component constant next to `CompWatcher` in `internal/logging/logger.go` (R14)
- [x] T002 [P] Add the constants for the new error codes `MESSAGE_TOO_LARGE`, `ARTIFACTS_TOO_LARGE`, `NOT_AN_AGENT_SESSION`, `SESSION_STOPPED`, `CORE_DAEMON_REQUIRED`, `TASK_TERMINAL`, `TASK_CONTENDED`, `CONTEXT_UNKNOWN` and `INTAKE_FAILED`, plus `ErrCodeInvalidInput` for the reused `INVALID_INPUT`, next to `ErrCodeNotFound` in `cmd/agent-deck/cli_utils.go` (`contracts/cli.md`, "Error codes")
- [x] T003 [P] Create the empty packages `internal/intake`, `internal/messaging` and `internal/cards`, each with a `doc.go` that names its role from the plan's structure decision

---

## Phase 2: Foundational

**Purpose**: storage, ids and the delivery adapters every story needs.

**Blocks every user story.** No story phase starts before this phase is green.

### Tests for the foundation

- [x] T004 [P] Write failing migration tests in `internal/statedb/messages_test.go` with `newTestDB(t)`: `Migrate()` creates `contexts` and `messages` with their indexes, and a second `Migrate()` changes nothing
- [x] T005 [P] Write failing migration tests in `internal/statedb/tasks_test.go`: `Migrate()` creates `tasks`, `task_artifacts` and `task_notifications`, a repeated `task_notifications` insert on the same key is a no-op, a state reached twice gets two rows, a new row keeps its `message_id` and starts with no attempts and a lease 30 seconds out, `ClaimTaskNotification` with a stale attempt count claims nothing, and `MarkTaskNotificationDelivered` closes one pending row and leaves an `abandoned` one as it is, and `ListPendingTaskNotificationsForTask(taskID, stateSeq)` returns the pending rows of that one state change, a row still inside its lease included, and no row of another change (`data-model.md` `task_notifications.task_id`, `task_notifications.recipient_session`, `task_notifications.state_seq`, `task_notifications.message_id`, `task_notifications.attempts`, `task_notifications.next_attempt_at`, `tasks.state_seq`)
- [x] T006 [P] Write failing migration tests in `internal/statedb/push_test.go`: `Migrate()` creates `push_targets` and `push_deliveries` with their indexes, one delivery exists per Push target per `state_seq`, `ClaimPushDelivery` with a stale attempt count claims nothing, a claim sets `next_attempt_at` `PushClaimLease` (45 seconds) after the claim, `RecordPushResult` writes nothing once the claim is stale, `ListPendingPushDeliveriesForTask(taskID, stateSeq)` returns that change's pending rows, a row still inside its lease included, and `AddPushTarget` inserts nothing once the Task's `state_seq` has moved (`data-model.md` `push_deliveries.state_seq`, `push_deliveries.attempts`)
- [x] T007 [P] Write failing migration tests in `internal/statedb/sentinel_test.go`: `Migrate()` creates `sentinel_scans`, a repeated insert on the same key is a no-op, a pending row turns `done` once, and `ListPendingSentinelScansFor(sessionID)` returns only that session's pending rows while `ListPendingSentinelScans()` returns every session's (`data-model.md` `sentinel_scans.session_id`, `sentinel_scans.status`)
- [x] T008 Write failing tests in `internal/statedb/tasks_test.go` for the writes that own a transaction: `ApplyTaskTransition` on the read `state_seq` writes the state change, its `task_notifications` rows, their `notification` Messages and the `push_deliveries` rows together; on a stale `state_seq` it writes none of them and reports no change; a busy retry replays the whole transaction once; the Artifacts and the history Message of a transition are written only when its compare-and-set applies, so a losing `complete` attaches nothing and a refused `input-required` writes no Message; an Artifact set that makes the Task's inline sum exceed `MaxTaskInlineBytes` returns `*ArtifactsTooLargeError` and writes nothing, the state change included; a terminal move sets a null `eta_notified_at` to the move's time; no `task_notifications` row or Message is written for a recipient missing from `instances`, and one is written for a recipient inside its delete undo window; and `InsertMessageWithTask` writes the Context, the Message, the Task and its Push targets together, or the Message alone for a plain send (R1; `data-model.md` `tasks.state_seq`, `task_notifications.message_id`, `push_deliveries.state_seq`)
- [x] T009 [P] Write failing adapter tests in `internal/intake/claude_test.go` against a fake target lookup and socket write, since `internal/send` already tests the socket write itself: one write gives a `transport_accepted` Receipt, and an `*send.Unavailable` gives a `failed` Receipt with no `tmux` fallback (R3, Q8)
- [x] T010 [P] Write failing adapter tests in `internal/intake/opencode_test.go` against a fake queue call: an accepted queue is `transport_accepted` and an unconfirmed one is `failed`, while the reply rules (a `data.id` starting with `msg_`, a matching `sessionID` and `delivery == "queue"`) stay tested in `internal/session/opencode_queue_test.go` (R3)
- [ ] T011 [P] Write failing adapter tests in `internal/intake/codex_test.go` against a `codex queue` stub: exit code 0 is `transport_accepted`, any other exit is `failed`, the child environment is built through `internal/childenv`, and a `codex queue` stub that forks a child holding standard output is killed with its whole process group (R3, R9)
- [x] T012 [P] Write failing tests in `internal/intake/adapter_test.go`, `internal/intake/deliver_test.go`, `internal/session/procgroup_output_test.go` and `internal/session/opencode_queue_test.go`: `For(inst)` returns no adapter for a shell session, a `pi` session and every tool not in the R3 table (C8); a `Deliver` that honors its context ends at `DeliverTimeout` (15 seconds, through a context deadline the test shortens) with a `failed` Receipt; a send lock held by another sender ends the wait at that deadline, not after `SendTargetLockWait`, and an expired context makes no write; a Claude target lookup that outlasts the deadline makes no write; and an `opencode api` stub that forks a child holding standard output is killed with its whole process group (R9)

### Implementation of the foundation

- [x] T013 Add `contextsSchema`, `messagesSchema` and `migrateMessages(e execer)` in `internal/statedb/messages.go`, called from `Migrate()` in `internal/statedb/statedb.go`, with typed insert and read functions, history ordered by `id` (`data-model.md` `contexts.id`, `messages.kind`, `messages.role`, `messages.from_session`, `messages.task_id`, `messages.ext_json`, `messages.receipt`, `messages.receipt_detail`)
- [x] T014 Add `tasksSchema`, `taskArtifactsSchema`, `taskNotificationsSchema` and `migrateTasks(e execer)` in `internal/statedb/tasks.go`, with typed insert and read functions (`data-model.md` `tasks.state`, `tasks.state_seq`, `tasks.state_reason`, `tasks.created_by_message_id`, `tasks.agent_session`, `tasks.client_session`, `tasks.eta`, `tasks.eta_notified_at`, `task_artifacts.parts_json`, `task_artifacts.inline_bytes`, `task_notifications.state_seq`, `task_notifications.message_id`, `task_notifications.status`, `task_notifications.attempts`, `task_notifications.next_attempt_at`), plus `ClaimTaskNotification(taskID, recipient, stateSeq, seenAttempts, next)`, which bumps `attempts` and sets `next_attempt_at` only where the row is pending and `attempts` equals `seenAttempts`, and `MarkTaskNotificationDelivered(taskID, recipient, stateSeq)`, which changes only a `pending` row, and `ListPendingTaskNotificationsForTask(taskID, stateSeq)`, which reads the pending rows of one state change whatever their `next_attempt_at`
- [x] T015 Add `pushTargetsSchema`, `pushDeliveriesSchema` and `migratePush(e execer)` in `internal/statedb/push.go`, with typed insert and read functions, `ClaimPushDelivery(id, seenAttempts, now)` on the same compare-and-set, which sets `next_attempt_at` to `now` plus `PushClaimLease` (45 seconds: the 30 second push timeout plus a 15 second margin), so no retry pass claims a row while its run can still be going, and `RecordPushResult(id, attempts, status, next, lastError)`, which writes only while `attempts` still equals the claim, `ListPendingPushDeliveriesForTask(taskID, stateSeq)`, and `AddPushTarget(p, seenSeq)`, which inserts the target only while the Task's `state_seq` still equals `seenSeq`, its SQL in a helper `insertPushTarget(e execer, p)` that replaces the public `InsertPushTarget` (`data-model.md` `push_targets.argv_json`, `push_deliveries.id`, `push_deliveries.state_seq`, `push_deliveries.status`, `push_deliveries.attempts`, `push_deliveries.first_attempt_at`, `push_deliveries.next_attempt_at`)
- [x] T016 Add `sentinelScansSchema` and `migrateSentinel(e execer)` in `internal/statedb/sentinel.go`, with `InsertSentinelScan`, `ListPendingSentinelScans()` for every session, the new `ListPendingSentinelScansFor(sessionID)` for one session over the primary key, and `MarkSentinelScanDone` (`data-model.md` `sentinel_scans.session_id`, `sentinel_scans.transcript_path`, `sentinel_scans.offset`, `sentinel_scans.status`)
- [x] T017 Add the new `StateDB.ApplyTaskTransition(...)` and `StateDB.InsertMessageWithTask(m, t, targets)` in `internal/statedb/tasks.go`, each one `Begin`/`Commit` inside `withBusyRetry` as `ReplaceScannedTriggers` does: the first runs the compare-and-set on `state_seq` (`WHERE id = ? AND state_seq = ?`), sets `eta_notified_at` to `At` on a terminal move when it is null, writes `TaskTransition.Artifacts` through `insertTaskArtifact(e execer, a)` after summing the Task's `inline_bytes` inside the transaction, returning `*ArtifactsTooLargeError` past `MaxTaskInlineBytes` (64 KB), writes `TaskTransition.HistoryMessage` through `insertMessage`, writes the `task_notifications` rows with their `notification` Messages, skipping a recipient that is neither in `instances` nor inside its delete undo window (a `PendingDeleteSweepMetaPrefix` metadata row), reads the Task's `push_targets` inside the transaction, writes the `push_deliveries` rows, and returns the new seq and whether it applied; every row is written through a helper that takes an `execer` and retries nothing per statement (`insertContext`, `insertMessage`, `insertTask`, `insertTaskNotification`, `insertPushDelivery`), the public `InsertContext`, `InsertMessage`, `InsertTask`, `InsertTaskNotification` and `EnsurePushDelivery` stay as wrappers that run their helper inside `withBusyRetry`, the Push targets are read by `listPushTargetIDs`, a `*sql.Tx` query that reads every row before the first insert, and new notification and delivery rows get `next_attempt_at` set `DeliveryLease` (30 seconds) after the change, so the transaction's one retry wraps the whole transaction; and `UpdateTaskState` is removed once `ApplyTaskTransition` exists, its tests moving to the new method, so no state change runs outside the transaction; a move to `canceled` also writes a `task_notifications` row with `recipient_session = agent_session` and its `notification` Message, and when `client_session` equals `agent_session` the two rows share a key, so one row and one Message serve both, keeping the first notice passed; the public `InsertTaskArtifact` is removed, so no Artifact is written outside a transition, and `TaskInlineBytes` stays as a read; the second inserts the Context (OR IGNORE), the Message, any new Task and its Push targets through `insertPushTarget` (R1, R5; `data-model.md` `tasks.state_seq`, `task_notifications.status`, `task_notifications.recipient_session`, `push_deliveries.id`)
- [x] T018 Define the `Adapter` interface, the `Receipt` type with the `comms` state names and `For(inst *session.Instance) (Adapter, bool)` in `internal/intake/adapter.go`, `intake.Deliver` with `DeliverTimeout` (15 seconds) as the context deadline of every delivery in `internal/intake/deliver.go`, and `withSendLock(ctx, inst, wait, prepare, write)` capping the lock wait at that deadline and checking the context once it holds the lock and again between `prepare` and `write`; add `session.OutputInOwnGroup(cmd)` in `internal/session/procgroup_output.go`, which runs a command in its own process group (`SysProcAttr.Setpgid`), killed whole at the deadline and once the leader exits, with `cmd.WaitDelay` 500 ms, and use it in `QueueOpenCodePrompt` and `runOpenCodeServiceCallContext`, where the `opencode api` commands are built (R3, R9)
- [x] T019 Move `resolveClaudeSocketTargetForInstance` from `cmd/agent-deck/session_send_transport.go` into `internal/session` as `ResolveClaudeSocketTarget(inst)`, beside `ClaudeConfigDirForSend`, and call it from `session send`, whose tests stay green; `internal/send` cannot hold it, because `internal/session` already imports it (R3; review rule 1)
- [x] T020 [P] Implement the Claude adapter in `internal/intake/claude.go` over `session.ResolveClaudeSocketTarget`, holding `session.AcquireSendLock` for the write
- [x] T021 [P] Implement the opencode adapter in `internal/intake/opencode.go` over `Instance.QueueOpenCodePrompt`, for Tool `opencode` gated by `SupportsOpenCodeQueue`, holding `session.AcquireSendLock` for the queue call (R3)
- [ ] T022 Run the Codex spike from R3: start a Codex TUI in a container pane, call `codex queue --thread <CodexSessionID> --message <text>` without `--resume`, and record the result in `internal/intake/codex.go` as the adapter, with its `Ready(ctx, inst)` (R4), holding the send lock through `withSendLock` and running `codex queue` through `session.OutputInOwnGroup` like the others (tested by T011), or as a removal from the `For` table if delivery fails
- [x] T023 Implement `Ready(ctx, inst)` for the Claude and opencode adapters in `internal/intake/claude.go` and `internal/intake/opencode.go` (the Codex one comes with T022), and `WaitReady(ctx, inst)` polling every 500 ms for at most 60 seconds, or until the `ctx` deadline if that comes first, in `internal/intake/adapter.go` (R4)
- [x] T024 Add the fake intake binaries the end-to-end tests use (a Claude socket server, an `opencode api` stub, a `codex queue` stub, a push command), each logging what it received to a file, in `internal/testutil/fakeintake/` (R15)
- [ ] T025 Add the A2A JSON encoders for Task, Message and Artifact, and the agent-deck to A2A state name map, in `internal/messaging/a2a.go` (`contracts/a2a-shapes.md`; `data-model.md` `tasks.state`)

**Checkpoint**: storage migrates, every adapter delivers or fails closed, and `make verify-docker` is green on `./internal/statedb/...` and `./internal/intake/...`.

---

## Phase 3: User story 1 - A Client session asks an Agent session for work and gets the result (P1) 🎯 MVP

**Goal**: a session sends a Message that creates a Task, the Agent session reports progress and a result, and the Client session gets one push per terminal or interrupted state.

**Independent test**: quickstart checks 1, 2 and 5. A plain Message reaches the fake Claude socket with nothing typed in the pane; a Task created with `--expect-result` ends in `TASK_STATE_COMPLETED` with one Artifact and one notification; each refusal leaves the `messages` and `tasks` row counts unchanged.

### Tests for user story 1

- [ ] T026 [P] [US1] Write failing tests for the `message send` checks in their contract order, one case per check, each asserting that no row was written, plus two accepted sends: a sender whose `AGENTDECK_PROFILE` differs from the resolved profile is stored with an empty `from_session` and gets no push (FR-002), and a plain `--start-if-stopped` send to a stopped target starts it and creates no Task (FR-044), in `internal/messaging/send_test.go` (`contracts/cli.md`, checks 1 to 7)
- [ ] T027 [US1] Write failing tests in `internal/messaging/send_test.go` for a failed intake: a plain Message whose delivery fails returns `INTAKE_FAILED` with the `message` and the `receipt`; a new Task moves to `failed` with the reason `delivery failed: <receipt detail>`, and the error carries `INTAKE_FAILED` with the Task id; a Task the Agent session moved to `working` before the failed Receipt keeps `working` (`contracts/cli.md`; `data-model.md` `tasks.state_reason`)
- [ ] T028 [US1] Write failing tests in `internal/messaging/send_test.go` for the `comms` ledger, with `session.SetCommsLedgerForTest`: with the ledger on, a send spools one record through `session.SpoolCommsSend` whose `req` is the Message id, and one per Receipt with the same id, through `session.SpoolCommsDelivery`; with it off, nothing is spooled; and the `messages` row is written either way (FR-041; R1)
- [ ] T029 [P] [US1] Write failing tests for the Task state machine in `internal/messaging/task_test.go`: every allowed move of the `data-model.md` state diagram passes, every move out of a terminal state fails with `TASK_TERMINAL` and changes nothing, the first terminal report wins, and two concurrent terminal reports on one read `state_seq` apply once: one succeeds, the other gets `TASK_TERMINAL`, and one set of notification rows exists; and a Task whose `state_seq` changes on every read gives up after 5 retries with `TransitionContendedError`; a move to `working` on a `working` Task succeeds with no change and no new `state_seq`, any other move the diagram lacks fails with `INVALID_INPUT` and changes nothing, a move with `opts.ExpectSeq` pointing at 0 applies on a fresh Task and, once the seq moved on, returns the current Task with no write, and a cancel of a Task whose `client_session` equals its `agent_session` writes one `task_notifications` row and one Message, carrying the cancel text for the Agent session (FR-011, FR-013, FR-014, Q4; `data-model.md` `tasks.state_seq`)
- [ ] T030 [US1] Write failing tests for the Artifact limit in `internal/messaging/task_test.go`: a `task complete` whose Artifacts make the Task's sum exceed the limit gets `*statedb.ArtifactsTooLargeError` from the transition, leaves the Task in its state and attaches nothing; `BuildArtifacts` makes one Artifact per flag: a `file://` part named after the base name for `--artifact-file`, refused with `INVALID_INPUT` when the path is not a regular file, an `https` part named after the last path segment, or the host, for `--artifact-link`, and an unnamed inline text part for `--artifact-text`; and a file part with a scheme other than `file://` or `https` is refused (FR-019; `data-model.md` `task_artifacts.inline_bytes`, `task_artifacts.parts_json`)
- [ ] T031 [P] [US1] Write failing tests for notifications in `internal/messaging/notify_test.go`: a move to `working` writes and sends nothing; a move to an interrupted or terminal state makes `Transition` write one pending `task_notifications` row, its `notification` Message and a lease 30 seconds out in the state change's transaction, and deliver nothing; `Notify`, run by the caller after the commit, claims the row, sends the Message to a running Client session and marks the row `delivered` on `transport_accepted`; a second `Notify` on the same attempt count sends nothing; a refused push leaves the row pending; the caller's `Notify` and push run reach the rows its own transition wrote at once, through `ListPendingTaskNotificationsForTask` and `ListPendingPushDeliveriesForTask` with the seq `Transition` returned, with no wait for the 30 second lease; and the Message never joins the Task's history (R5, C25; `data-model.md` `messages.kind`, `messages.task_id`, `task_notifications.message_id`, `task_notifications.attempts`, `task_notifications.status`)
- [ ] T032 [P] [US1] Write failing CLI tests in `cmd/agent-deck/message_cmd_test.go` and `cmd/agent-deck/task_cmd_test.go` for the success JSON, the `{success:false,error,code}` error shape and the exit codes; a `task` subcommand that gets `TransitionContendedError` prints `TASK_CONTENDED` and exits non-zero (`contracts/cli.md`)
- [ ] T033 [P] [US1] Write a failing sentinel test in `internal/session/done_sentinel_test.go`: `task=<id>` before `summary=` is parsed, a `task=` inside the summary text names no Task, a sentinel without `task=` parses as today, and `summary=` still runs to the end of the line (R10)
- [ ] T034 [P] [US1] Write failing tests in `internal/session/transcript_done_scan_test.go` for `ScanTranscriptFromOffsetForDone(path, offset)`: it reads every main-chain assistant record from `offset` up to the next main-chain user record and ignores later turns; a sentinel in the second of two split assistant records applies; a user record first is done with no sentinel; the end of the file with neither is pending; and a missing file is not pending; and direct tests of `ScanTranscriptTailForHookDone(path)`, which returns its result and an offset: a last main-chain assistant record with no text block is pending; it reads every main-chain assistant record after the last main-chain user record, so a sentinel in the first of two split assistant records applies; the offset it reports is the byte just after that user record; and feeding that offset to `ScanTranscriptFromOffsetForDone` gives the same sentinel (R10; `data-model.md` `sentinel_scans.offset`)
- [ ] T035 [P] [US1] Write failing hook tests in `cmd/agent-deck/hook_handler_test.go` and `cmd/agent-deck/codex_hooks_cmd_test.go`: a pending sentinel scan writes one `sentinel_scans` row with `offset` set to the byte just after the last main-chain user record, which `ScanTranscriptTailForHookDone` reports, then the `.sentinel-pending` marker, and the hook returns without waiting; the session's next lifecycle hook run drains only that session's rows and applies the state; a drain that runs after turn N+1 landed still applies turn N's sentinel; a lifecycle hook with no marker and a Stop with no sentinel open no `state.db`; a `PreToolUse` hook drains nothing; a Stop whose transcript ends on a main-chain assistant record with no text block, a thinking-only tail, writes a `sentinel_scans` row as pending; a drain whose `ListPendingSentinelScansFor` returns an injected error writes the marker again; a Codex notify whose sentinel carries `task=` applies it through `handleCodexNotify`; and a hook-applied state starts the detached `messaging deliver-pushes` child with `--profile` resolved from the session's `AGENTDECK_PROFILE` and `--state-seq` set to the seq the apply returned, tested on a non-default profile, instead of pushing in the hook; a direct hook apply that gets `TransitionContendedError` writes a `sentinel_scans` row at that same offset, then the marker, and the next drain applies it; and a drain row whose apply contends stays `pending` and the marker is written again, while a row whose apply succeeds or gets `TASK_TERMINAL` turns `done` (R10; `data-model.md` `sentinel_scans.offset`, `sentinel_scans.status`)
- [ ] T036 [US1] Write a failing end-to-end test in `cmd/agent-deck/message_e2e_test.go` with real `tmux` and the T024 fakes that runs quickstart checks 1 and 2

### Implementation for user story 1

- [ ] T037 [US1] Implement the 64 KB text check, counting UTF-8 bytes and refusing, never cutting, in `internal/messaging/send.go` (FR-007; review rule 3)
- [ ] T038 [US1] Implement `messaging.Send` in `internal/messaging/send.go`: the seven checks in order, then the Message row, any Task row and its `--push-cmd` Push target through `StateDB.InsertMessageWithTask(m, t, targets)` (T017), then delivery through `intake.For`, then the Receipt update; a failed Receipt on a new Task moves it to `failed` through `Transition` with `opts.ExpectSeq` 0, so a Task the Agent session already reported on keeps its state, runs the same post-commit delivery as T044 over the rows that move wrote, and returns `INTAKE_FAILED`; a failed reply keeps its `task_id` and its `failed` Receipt, so it stays in the Task's history, and the Task stays `input_required` (FR-041; `data-model.md` `messages.receipt`, `tasks.state_reason`, `tasks.created_by_message_id`, `tasks.client_session`; R1, R5)
- [ ] T039 [US1] Spool each send and each Receipt to the `comms` ledger in `messaging.Send`, through `session.SpoolCommsSend` with the Message id as `req` and `session.SpoolCommsDelivery` with the same id, as `session send` does, with no `session.CommsLedgerEnabled()` guard of its own, because both are no-ops with the ledger off, never through `comms.Open`, whose only writer is the daemon (FR-041; R1)
- [ ] T040 [US1] Implement `messaging.Transition(db, taskID, to, opts)` in `internal/messaging/task.go`, the one function every state change goes through: it reads the Task and checks the move: a move to `working` on a `working` Task returns success with no write and no new seq, and any other move the state diagram lacks fails with `INVALID_INPUT`; otherwise it calls `StateDB.ApplyTaskTransition` (T017) with the read `state_seq`, which writes the `task_notifications` rows with their `notification` Messages and the `push_deliveries` rows, each with a lease 30 seconds out, in the state change's transaction; when no row changed it reads again and returns `TASK_TERMINAL` for a terminal Task, or checks and retries otherwise, at most 5 times, then returns the new typed `TransitionContendedError` naming the Task, which the `task` subcommands print as `TASK_CONTENDED` and on which the sentinel drain and the Core daemon passes leave their row pending for the next pass; with `opts.ExpectSeq`, a `*int64` so seq 0 counts, set it applies only on that seq, and on any other seq returns the current Task with no write, no retry and no `TASK_CONTENDED`; `ApplyTaskTransition` writes no `task_notifications` row for a recipient missing from `instances` and outside its delete undo window, so a deleted Client session gets none and an undone delete loses none; it passes a cancel's Agent session notice before the Client session's, so a self-session cancel keeps the cancel text; it only writes and commits, and delivers nothing (R1, R5; `data-model.md` `tasks.state`, `tasks.state_seq`, `task_notifications.status`)
- [ ] T041 [US1] Implement `messaging.BuildArtifacts` in `internal/messaging/task.go`, which turns the Artifact flags into `statedb.TaskArtifactRow` values with their `inline_bytes` and refuses a bad scheme or a missing file with `INVALID_INPUT`; the Task-wide limit lives in `ApplyTaskTransition` (T017), and the `task` command prints its `*statedb.ArtifactsTooLargeError` as `ARTIFACTS_TOO_LARGE` with the hint to write a file and link it (FR-019; `data-model.md` `task_artifacts.inline_bytes`, `task_artifacts.parts_json`)
- [ ] T042 [US1] Implement `messaging.Notify` in `internal/messaging/notify.go`, run by the caller after `Transition` commits (the CLI and the Core daemon inline, the Claude and Codex hooks through the `deliver-pushes` child), claiming each pending row with `ClaimTaskNotification`, which sets `next_attempt_at` to `now` plus `NotifyClaimLease` (30 seconds: `DeliverTimeout` plus a 15 second margin that covers the 10.15 second socket tail, since no write starts after the deadline, R9), sending its Message through `intake.Deliver` for a running recipient, the Client session or, on a cancel, the Agent session, closing it with `MarkTaskNotificationDelivered` on `transport_accepted`, which changes only a `pending` row, and writing any other outcome through a new `StateDB.RecordTaskNotificationResult(taskID, recipient, stateSeq, seenAttempts, status, next)` in `internal/statedb/tasks.go`, a compare-and-set on `attempts` like `RecordPushResult` (R5; `data-model.md` `messages.kind`, `task_notifications.message_id`, `task_notifications.status`)
- [ ] T043 [US1] Add the `message send` command, which parses flags, resolves the profile with `session.ResolveProfileForStorage` first and prints through `CLIOutput`, in `cmd/agent-deck/message_cmd.go`, registered in `cmd/agent-deck/main.go`
- [ ] T044 [US1] Add the `task` command with `get`, `working`, `complete` and `fail`, the repeatable Artifact flags `--artifact-file`, `--artifact-link` and `--artifact-text`, passed to the transition as `TaskTransition.Artifacts`, running `messaging.Notify` and the Push target deliveries inline after each commit over the rows that transition wrote, read with `ListPendingTaskNotificationsForTask` and `ListPendingPushDeliveriesForTask` and the seq `Transition` returned, never over the due rows, which a fresh row's lease hides, in `cmd/agent-deck/task_cmd.go`, registered in `cmd/agent-deck/main.go`
- [ ] T045 [US1] Read the optional `task=` field in `ParseDoneSentinel` in `internal/session/done_sentinel.go`, only from the text before `summary=`, and apply it through `messaging.Transition` from `detectDoneSentinel` in `cmd/agent-deck/hook_handler.go` and from `codexNotifyDoneSignal` in `handleCodexNotify` in `cmd/agent-deck/codex_hooks_cmd.go`, with the profile from `session.ResolveProfileForStorage("")`; a pending scan writes a `sentinel_scans` row whose `offset` is the byte just after the last main-chain user record before the scanned assistant records, which `ScanTranscriptTailForHookDone` reports, then the `<hooks dir>/<instance-id>.sentinel-pending` marker beside the status file from `getHooksDir()`, instead of waiting; a direct apply that gets `TransitionContendedError` writes the same row and marker at the same offset, so the drain reads the sentinel again; the hook scan goes through a new `ScanTranscriptTailForHookDone(path)` beside `ScanTranscriptTailForDone` in `internal/session/transcript_done_scan.go`, which scans every main-chain assistant record after the last main-chain user record, the records the drain reads, reports pending for a last main-chain assistant record with no text block, and returns the offset; the Transition daemon rescan in `internal/session/transition_daemon.go` moves to it too, since it retries a pending result on its next poll, while the conditional archive check in `cmd/agent-deck/session_lifecycle_cmd.go` keeps `ScanTranscriptTailForDone`, because it refuses on both results; and the `.sentinel-pending` suffix joins the `hookArtifactID` list in `internal/session/hook_cleanup.go`, with a test in `internal/session/hook_cleanup_test.go` that the hook cleanup removes a deleted session's marker (R10)
- [ ] T046 [US1] Implement `ScanTranscriptFromOffsetForDone(path, offset)` in `internal/session/transcript_done_scan.go`, reading every main-chain assistant record from `offset` up to the next main-chain user record: a sentinel in any of them applies, a user record first is done with no sentinel, and the end of the file with neither is pending (R10; `data-model.md` `sentinel_scans.offset`)
- [ ] T047 [US1] Implement `messaging.DrainSessionSentinelScans(db, sessionID)` over `ListPendingSentinelScansFor` and `messaging.DrainSentinelScans(db)` over `ListPendingSentinelScans`, sharing one per-row function over `ScanTranscriptFromOffsetForDone` with no freshness window, which applies the scan's result first and calls `MarkSentinelScanDone` only after the apply succeeds, gets `TASK_TERMINAL` or finds nothing to apply, leaving a contended row `pending`, turning a row still pending 24 hours after `created_at` to `done`, with a `sentinel_drain_failed` log, in `internal/messaging/sentinel.go`; each lifecycle hook run in `cmd/agent-deck/hook_handler.go` calls the session drain after the `PreToolUse` early return, only when the `.sentinel-pending` marker exists, removing the marker before it lists and writing it again when a row stays pending or when opening `state.db`, the list or any row fails, and starts the `deliver-pushes` child for a state it applies (R10; `data-model.md` `sentinel_scans.status`, `sentinel_scans.created_at`)
- [ ] T048 [US1] Add the hidden `messaging` command with `deliver-pushes --profile <resolved> --state-seq <n> <task-id>`, which sends the pending notifications and runs the Push target deliveries of that one state change, read with `ListPendingTaskNotificationsForTask` and `ListPendingPushDeliveriesForTask`, and start it detached with an environment built through `internal/childenv` from the Claude hook path in `cmd/agent-deck/hook_handler.go` and the Codex path in `handleCodexNotify`, each passing the profile from `session.ResolveProfileForStorage("")` and the seq the apply returned, with a `delivery_child_start_failed` log when the start fails, in `cmd/agent-deck/messaging_cmd.go`, registered in `cmd/agent-deck/main.go` (R9, R10, R14)
- [ ] T049 [P] [US1] Add the help golden files `message.golden` and `task.golden`, whose text names `msg` as the separate ledger reader, in `cmd/agent-deck/testdata/goldens/` (R13)

**Checkpoint**: user story 1 works alone. This is the MVP, and its PR slice ends here.

---

## Phase 4: User story 2 - An Agent session asks a question back (P1)

**Goal**: the Agent session moves a Task to input required with a question, the Client session answers with a Message naming the Task, and the Task resumes.

**Independent test**: quickstart check 4. The reply returns the same Task as `TASK_STATE_WORKING` with a separate `receipt`, and `task get --history` lists the question and the reply in order.

### Tests for user story 2

- [ ] T050 [P] [US2] Write failing tests in `internal/messaging/send_test.go` for replies: a reply to `input_required` moves the Task to `working`, a reply to `submitted` or `working` changes no state, a reply to a terminal Task fails with `TASK_TERMINAL`, a Context that differs from the Task's fails, a reply whose Task changed after the check, to a terminal state or to a new `input_required` question, returns success with the Task in its current state and moves nothing, and a `--task` send with `--expect-result` creates no new Task and, naming no Context, joins the Task's Context (FR-015, FR-043; `data-model.md` `messages.task_id`, `contexts.id`)
- [ ] T051 [US2] Write failing tests in `internal/messaging/send_test.go` for a failed reply: the intake refuses it, the error carries `INTAKE_FAILED`, the Task stays in `input_required`, and the reply stays in the Task's history with its `failed` Receipt (FR-041; `contracts/cli.md`)
- [ ] T052 [P] [US2] Write failing tests in `internal/messaging/task_test.go` for history: it starts with the creating Message, then lists every Message whose `task_id` is the Task, a failed reply included, ordered by `id`, and holds no notification (R2, C24, C25)
- [ ] T053 [US2] Extend `cmd/agent-deck/message_e2e_test.go` with quickstart check 4

### Implementation for user story 2

- [ ] T054 [US2] Implement the reply path in `messaging.Send` in `internal/messaging/send.go`: the Task check, the Context match, and the move from `input_required` to `working` through `Transition` only once the reply's Receipt is `transport_accepted`, with `opts.ExpectSeq` set to the `state_seq` read at check 5, so a Task that changed after the check keeps its state and the reply returns success with the Task as it now is (`contracts/cli.md`; `data-model.md` `messages.task_id`, `messages.context_id`)
- [ ] T055 [US2] Implement `History(db, taskID)` in `internal/messaging/task.go`, ordered by `id` (R2; `data-model.md` `tasks.created_by_message_id`)
- [ ] T056 [US2] Add `task input-required <id> --message <text>`, whose text is passed to the transition as `TaskTransition.HistoryMessage`, a `ROLE_AGENT` Message written only when the move applies, and `task get --history`, in `cmd/agent-deck/task_cmd.go`
- [ ] T057 [US2] Add the `reply` case to the success JSON, which returns the named Task in its current state next to a separate `receipt`, in `cmd/agent-deck/message_cmd.go` (C21)

**Checkpoint**: stories 1 and 2 work together and alone.

---

## Phase 5: User story 3 - A Script client follows a Task without polling (P2)

**Goal**: a script with no session registers a Push target command, or blocks on `task wait`, and learns each terminal or interrupted state once.

**Independent test**: quickstart check 7. The fake push command records three runs with one `AGENTDECK_DELIVERY_ID`, 30 seconds and 1 minute apart, and `task get` shows the delivery as `delivered`.

### Tests for user story 3

- [ ] T058 [P] [US3] Write failing tests for the retry schedule as a pure function of the attempt number and the first attempt time, including the switch to `abandoned` after 24 hours with `next_attempt_at` set to NULL, in `internal/messaging/push_test.go` (R9; `data-model.md` `push_deliveries.next_attempt_at`, `push_deliveries.status`)
- [ ] T059 [US3] Write failing tests in `internal/messaging/push_test.go` for one run: no shell, the three environment variables, the Task JSON on standard input, exit code 0 as delivered, and a 30 second timeout as a failed attempt that also kills a child the command forked, through the process group, and returns within `cmd.WaitDelay` when a grandchild escaped the group and holds standard output, counting exit code 0 as delivered even though `Wait` returns `exec.ErrWaitDelay`; a command killed at the deadline counts as failed, even one that was about to exit 0; and a missing binary, which leaves `cmd.ProcessState` nil, counts as failed with no panic (R9; `data-model.md` `push_targets.argv_json`)
- [ ] T060 [P] [US3] Write failing tests in `internal/messaging/jobs_test.go` with `fakeclock`: `RunJobs` reruns a due delivery, runs once at start, returns only after its goroutine stops when `ctx` is canceled, and logs `push_abandoned` on `CompMessaging` when a delivery turns `abandoned` (R8; review rule 4)
- [ ] T061 [P] [US3] Write failing tests for `task wait` in `cmd/agent-deck/task_cmd_test.go`: it returns on a listed state, re-reads `state.db` when a `task.state` frame is dropped, exits non-zero on `--timeout`, and exits non-zero at once with `TASK_TERMINAL` and the Task when the Task reaches a terminal state outside `--until`; and `task get` shows an abandoned delivery as `abandoned`; `task push add` on a terminal Task fails with `TASK_TERMINAL` and writes no row, and a target added to an `input_required` Task gets no delivery for that state and fires on the next state change (R12; `data-model.md` `push_deliveries.status`)
- [ ] T062 [US3] Write a failing CLI test in `cmd/agent-deck/message_cmd_test.go` showing that `--push-cmd` with no running Core daemon fails with `CORE_DAEMON_REQUIRED` and records nothing, for `stale`, `unknown` and `absent` probe results (R8)

### Implementation for user story 3

- [ ] T063 [US3] Implement, over the `push_deliveries` rows that `ApplyTaskTransition` (T017) writes in the state change's transaction, the first attempt after the commit in the command that changed the state, over the rows `ListPendingPushDeliveriesForTask` returns for the seq that change wrote, each attempt claimed with `ClaimPushDelivery`, which holds the row for `PushClaimLease`, and closed with `RecordPushResult`, a zero next time on `abandoned`, and the retry schedule, in `internal/messaging/push.go` (Q19; `data-model.md` `push_deliveries.id`, `push_deliveries.attempts`, `push_deliveries.first_attempt_at`)
- [ ] T064 [US3] Implement the run itself, with environment built through `internal/childenv` and no shell, through `session.OutputInOwnGroup` (its own process group, killed whole at 30 seconds, with `cmd.WaitDelay` 500 ms), counting a run as delivered when `Wait` returns nil, or returns `exec.ErrWaitDelay` with a non-nil `cmd.ProcessState` whose `Success()` is true, in `internal/messaging/push.go` (R9)
- [ ] T065 [US3] Implement `messaging.RunJobs(ctx, db)` in `internal/messaging/jobs.go`, ticking every 5 seconds, plus `push_attempt_failed` and `push_abandoned` logs on `CompMessaging` (R8, R14)
- [ ] T066 [US3] Open the resolved profile's `state.db` with `statedb.Open` after `daemon.lock` is acquired in `daemonServe` in `cmd/agent-deck/daemon_cmd.go`, then start `RunJobs` with its own cancel func; once `srv.Serve` returns for any reason, a `daemon stop` request included, cancel and join it through a `sync.WaitGroup` and close the database, before every exit call rather than in a defer, because `exitCLI` skips defers (R8; review rule 4)
- [ ] T067 [US3] Add the `daemon.Probe` check that accepts only `running` to `--push-cmd` in `cmd/agent-deck/message_cmd.go` and to `task push add` in `cmd/agent-deck/task_cmd.go` (R8)
- [ ] T068 [US3] Add the `task.state` event kind, committed with `Bus.Commit` by `Transition`, in `internal/messaging/events.go` (R12)
- [ ] T069 [US3] Add `task wait`, which exits at once with `TASK_TERMINAL` when the Task ends outside `--until`, and `task push add`, which writes through `StateDB.AddPushTarget` with the seq it read, fails with `TASK_TERMINAL` on a terminal Task and retries a lost compare-and-set at most 5 times before `TASK_CONTENDED`, and the delivery `status` per Push target in `task get`, in `cmd/agent-deck/task_cmd.go` (`data-model.md` `push_deliveries.status`)

**Checkpoint**: a script follows a Task to its end with no session and no polling loop of its own.

---

## Phase 6: User story 4 - A Client discovers which sessions can take Messages (P2)

**Goal**: a Client lists the sessions that accept Messages, each with one Agent Card.

**Independent test**: quickstart check 8. `session card` prints one card with one skill, and a session whose Role has a blank `spec.description` is missing from `session cards`, while `session card` on it fails with an error naming `spec.description`.

### Tests for user story 4

- [ ] T070 [P] [US4] Write failing tests for `cards.Build(inst, defs)` in `internal/cards/build_test.go`: a Role card; a card with no Adopted Agent; no card without an adapter; the error naming `spec.description` for a blank description; the error naming the file for a matched Definition with a `LoadError`; the error naming the Role for a `spec.role` whose Role is not loaded; a title card plus one `card_definition_unreadable` log per file for an `agent.yaml` that is not YAML; and every error carries the text that `session card` and `message send` print under `NOT_AN_AGENT_SESSION` (R11, C5, C14)
- [ ] T071 [P] [US4] Write failing CLI tests in `cmd/agent-deck/session_card_cmd_test.go`: one bad Role never fails `session cards` (C23)

### Implementation for user story 4

- [ ] T072 [US4] Implement `cards.Build` over `agents.LoadAll`, matching `spec.runtime.adoptedSessionId` in Definitions with a `LoadError` too, with `version` from the Role's `metadata.version` or `1`, in `internal/cards/build.go` (R11; `contracts/a2a-shapes.md`, Agent Card)
- [ ] T073 [US4] Use `cards.Build` as check 4 of `messaging.Send` in `internal/messaging/send.go`, so a target with no card is refused before any Task exists, and every build error is refused with `NOT_AN_AGENT_SESSION` and the builder's text (C22; FR-042; R11)
- [ ] T074 [US4] Add `session card` and `session cards` in `cmd/agent-deck/session_card_cmd.go`, dispatched from `cmd/agent-deck/session_cmd.go`
- [ ] T075 [P] [US4] Add the help golden files for both subcommands in `cmd/agent-deck/testdata/goldens/`

**Checkpoint**: discovery works alone, and `message send` refuses what discovery hides.

---

## Phase 7: User story 5 - Tasks stay truthful when sessions stop, restart, or run late (P3)

**Goal**: ETA reminders, cancel, the restart list, deletion, start if stopped, Core daemon catch-up and the catch-up list for a stopped Client session.

**Independent test**: quickstart checks 3 and 6, plus the ETA case: a Task with an ETA in the past gets one ETA Message from the Core daemon and reads as overdue, while its state does not move.

### Tests for user story 5

- [ ] T076 [P] [US5] Write failing tests in `internal/messaging/jobs_test.go`: an ETA Message is sent once and sets `eta_notified_at`, through a `task_notifications` row with `state_seq = ETANoticeSeq` and a `messages` row of kind `notification`; a Task that reached a terminal state before its ETA gets no ETA Message and leaves the ETA scan; only a running Client session gets the ETA row, while a stopped Client session, a Script client and a deleted Client session get no Message, still read as overdue and still settle `eta_notified_at` through `MarkETANotified` with a nil notice; a Client session missing from `instances` but backed by a live `pending_delete_sweep` record leaves `eta_notified_at` null until a later pass; an ETA row is never in a start list; a refused send leaves the row pending for the R9 retry; an ETA row whose Task turned terminal before the push turns `abandoned` with no send, its check refusing with `intake.ErrCheckRefused`, while a plain delivery refusal of the same row leaves it pending; an ETA that came due while the Core daemon was stopped is sent on its first pass; overdue is computed on read; and no timer moves a state (FR-017, FR-025, FR-028; `data-model.md` `tasks.eta`, `tasks.eta_notified_at`)
- [ ] T077 [P] [US5] Write failing tests in `internal/messaging/startlists_test.go`: an Agent session with open Tasks gets one list on start, leaving out a Task whose creating Message has no `transport_accepted` Receipt; a Client session with pending notifications gets one list, read through `ListPendingTaskNotifications`, which leaves out an ETA row (`state_seq = ETANoticeSeq`) and carries a parked row, claimed with `ClaimTaskNotification`, and each claimed row turns `delivered` through `MarkTaskNotificationDelivered`; a push that claimed a row first keeps it out of the list; a row written after the list was built stays pending; a start with nothing pending sends nothing and starts no child process; and a `session restart --if-idle` sends the lists once (R6; `data-model.md` `task_notifications.attempts`, `task_notifications.status`)
- [ ] T078 [P] [US5] Write failing tests in `internal/messaging/notify_test.go`: a stopped Client session gets a pending row and no start, a deleted Client session gets no row, and a `working` state never gets a row (C2; `data-model.md` `task_notifications.status`)
- [ ] T079 [US5] Write failing tests in `internal/messaging/jobs_test.go` with `fakeclock`: `RunJobs` retries a pending `task_notifications` row of a running Client session on the R9 schedule, stops 24 hours after `created_at` with the row still pending and its `next_attempt_at` NULL, so `ListDueTaskNotifications` no longer returns it, never starts a stopped recipient session, parks that recipient's row through `RecordTaskNotificationResult` with no next time, which applies only while `attempts` holds the value read, turns an ETA row `abandoned`, at park or at the 24 hour stop, since no list carries it, and turns `abandoned` instead of parking the row of a recipient neither in `instances` nor backed by a live `pending_delete_sweep` record, one whose owner is this process or still running (`pendingSweepOwnerRunning`), and a row parked for a stopped recipient whose `instances` row is then removed without the delete hook turns `abandoned` on the next pass, through the deleted-session sweep (R5, R7, R8, C2; `data-model.md` `task_notifications.attempts`, `task_notifications.next_attempt_at`, `task_notifications.status`)
- [ ] T080 [P] [US5] Write failing tests in `internal/session/removed_session_test.go` and `internal/messaging/removed_test.go`: a final delete runs `session.RemovedSessionHook` once with the profile and id and an undone delete never runs it; the `internal/messaging` hook moves every open Task of that Agent session to `failed` with the reason `agent session deleted`, and turns that recipient's pending notifications `abandoned` with `next_attempt_at` set to NULL, keeping the rows; the hook returns the `(taskID, stateSeq)` pair of every Task it failed, the hook fails the Tasks before it abandons the rows, so a Task whose Client session is its own Agent session leaves no pending row; a CLI, TUI or web delete starts one detached `deliver-pushes` child per pair, and the Core daemon sweep delivers inline, so the Client session of a failed Task gets its first push (R7; `data-model.md` `tasks.state_reason`, `task_notifications.status`)
- [ ] T081 [US5] Write failing tests in `internal/messaging/jobs_test.go`: a job pass fails the open Tasks whose Agent session is missing from `instances` with `agent session deleted`, fails them with `agent session moved to another profile` when the id is found in another profile, skips an id with a live `pending_delete_sweep` record, and drains every session's pending `sentinel_scans`; a sweep whose fail move contends leaves the Task open for the next pass to fail, and a contended drain row stays `pending` (R7, R10; `data-model.md` `tasks.state_reason`)
- [ ] T082 [P] [US5] Write failing tests in `internal/ui/home_test.go` and a new `internal/ui/web_mutator_delete_sweep_test.go`: when `MarkPendingDeleteSweep` fails, the TUI `deleteSession`, `removeSession` and `bulkRemoveErrored`, which aborts only the failed id, and the web delete abort before any kill or row removal, report the error, and keep the session as it was, with its worktrees and row, the TUI leaving its list, its group tree, which holds the session once, and its undo stack unchanged; and a repeated `sessionDeletedMsg` for an id still on the undo stack, as `bulkRemoveErrored` can send, leaves its Tasks open and its record in place, and a `sessionDeletedMsg` dropped by the reload guard clears this process's record for an id not on the undo stack (R7)
- [ ] T083 [P] [US5] Write failing tests in `internal/messaging/send_test.go` for start if stopped: a stopped target without the flag fails with `SESSION_STOPPED`, and a target that never reaches a ready intake, the 60 second wait cut short by a `ctx` deadline the test passes, fails the Task with the reason `agent session did not start` and returns `INTAKE_FAILED` with the Task id, and a start caused by the Message commits one `session.started_by_message` event keyed by the started session with `{sender_session_id, message_id, task_id}`, both when the intake gets ready and when it times out, while an `Instance.Start` that fails commits no event, fails the Task with the reason `agent session did not start` and returns `INTAKE_FAILED` (FR-008, FR-009, R12; `data-model.md` `tasks.state_reason`)
- [ ] T084 [P] [US5] Write failing tests in `internal/messaging/task_test.go` for cancel: `task cancel` moves the Task to `canceled`, and `ApplyTaskTransition` writes, in the same transaction, one `task_notifications` row with `recipient_session = agent_session` and its `notification` Message beside the Client session's row; the caller's `Notify` pushes it to a running Agent session, a stopped Agent session keeps it pending, and its next start list carries the cancel and closes the row, and a cancel of a terminal Task fails with `TASK_TERMINAL` (FR-014; R5; `data-model.md` `task_notifications.recipient_session`, `tasks.agent_session`)
- [ ] T085 [US5] Extend `cmd/agent-deck/message_e2e_test.go` with quickstart checks 3 and 6

### Implementation for user story 5

- [ ] T086 [US5] Add the ETA scan and the ETA Message to `RunJobs` in `internal/messaging/jobs.go`, over a new `StateDB.ListDueETATasks(now)`, which reads the `idx_tasks_eta_due` index, and a new `StateDB.MarkETANotified(taskID, notice, at)` in `internal/statedb/tasks.go`, which sets `eta_notified_at` only while it is null and writes the notice's `messages` row of kind `notification` and its `task_notifications` row with `state_seq = ETANoticeSeq` (-1) in the same transaction, a stopped Client session, a Script client or a deleted Client session getting no notice, and a Client session missing from `instances` but backed by a live `pending_delete_sweep` record leaving `eta_notified_at` null for the next pass, read through a new `session.RecipientDeleted(db, id) (bool, error)` in `internal/session/pending_delete_sweep.go`, which applies the `ReconcileRemovedSessionSweeps` owner rule to one snapshot read by a new `StateDB.RecipientPresence(id)` in `internal/statedb/tasks.go`, one `SELECT` that returns whether `id` is in `instances` and the owner of its record, next to the existing existence-only `recipientPresent(tx, id)`, renamed `recipientRowOrRecord` so the two are not confused; every caller skips the id for that pass when the read fails, with tests in `internal/session/pending_delete_sweep_test.go`, a read error among them, and `internal/statedb/tasks_test.go`; the pass then runs `Notify` on that row, which reads the Task inside the recipient's send lock, through a new `check func() error` argument of `intake.Deliver` and `Adapter.Deliver`, which every adapter hands to `withSendLock` for its prepare phase, after the lock and before the last context check, and abandons the row with no send if the Task is terminal, the check returning `intake.ErrCheckRefused`, defined in `internal/intake/deliver.go` and wrapped with `%w`, which `Notify` tells from a refused delivery with `errors.Is`; the opencode and Codex adapters pass the check as their prepare phase and the Claude adapter runs it before its socket lookup, with tests in `internal/intake/deliver_test.go`, `internal/intake/claude_test.go`, `internal/intake/opencode_test.go` and, if T022 keeps the Codex adapter, `internal/intake/codex_test.go` that the check runs while the send lock is held and before the write, and that a refusal writes nothing and returns `ErrCheckRefused`; with the `eta_message_sent` log, and the overdue flag in the A2A Task encoder in `internal/messaging/a2a.go` (`data-model.md` `tasks.eta`, `tasks.eta_notified_at`)
- [ ] T087 [US5] Accept `--eta` as RFC 3339 or a duration, behind the Core daemon check, in `cmd/agent-deck/message_cmd.go` (FR-025, FR-027)
- [ ] T088 [US5] Add `task cancel`, which moves the Task to `canceled` through `Transition`, whose transaction writes the Agent session's `task_notifications` row, and runs `Notify` after the commit like any other state change, in `internal/messaging/task.go` and `cmd/agent-deck/task_cmd.go` (FR-014)
- [ ] T089 [US5] Skip the push attempt for any stopped recipient session, Client or Agent, in `messaging.Notify` in `internal/messaging/notify.go`, starting nothing; on a Core daemon pass, park the row through `StateDB.RecordTaskNotificationResult` (T042) with the status `pending` and no next time, and turn an ETA row `abandoned` instead; for a recipient that `session.RecipientDeleted(db, id)` from T086 reports deleted, turn every pending row `abandoned` through a new `StateDB.AbandonTaskNotificationsFor(recipient)` in `internal/statedb/tasks.go`, which changes rows only while no `instances` row has the recipient's id, with a test in `internal/statedb/tasks_test.go` that it changes nothing while such a row exists (R5, R8, C2; `data-model.md` `task_notifications.status`, `task_notifications.next_attempt_at`)
- [ ] T090 [US5] Add the notification retry over `ListDueTaskNotifications`, claimed with `ClaimTaskNotification`, each refused retry writing the next R9 time through `RecordTaskNotificationResult`, the last one no next time, or `abandoned` for an ETA row; the deleted-session sweep, which reads each Agent session through `session.RecipientDeleted` from T086 and so skips any id with a live `pending_delete_sweep` record and looks a missing id up in every profile from `session.ListProfiles()` before it fails the Task; the same sweep turns `abandoned` the pending rows of every recipient that `session.RecipientDeleted` reports deleted, through `StateDB.AbandonTaskNotificationsFor` from T089, and finds them through a new `StateDB.ListPendingNotificationRecipients()`, which selects the distinct `recipient_session` of pending rows through the `(status, next_attempt_at)` index, with a `statedb` test that it returns each id once, for pending rows only and ETA rows included; and the all-sessions sentinel drain `messaging.DrainSentinelScans` to `RunJobs` in `internal/messaging/jobs.go`, with `notification_retry_failed` and `notification_retry_stopped` logs on `CompMessaging` (R5, R7, R8, R10; `data-model.md` `task_notifications.attempts`, `task_notifications.next_attempt_at`, `tasks.state_reason`)
- [ ] T091 [US5] Implement `messaging.DeliverStartLists(profile, id)` in `internal/messaging/startlists.go`, over the existing `StateDB.ListPendingTaskNotifications(recipient)` in `internal/statedb/tasks.go`, adding `AND state_seq >= 0` to its query and doc comment, with a test in `internal/statedb/tasks_test.go` that an ETA row is left out, and the hidden `messaging deliver-start-lists --profile <resolved> <id>` in `cmd/agent-deck/messaging_cmd.go`, run from a new `session.PostStartHook(db *statedb.StateDB, profile, id string)` that `internal/messaging` sets at init, each call site running it inside `i.withOwningStateDB`, which hands over the store the instance was loaded from or saved to, with the profile from `i.owningStore()`, falling back to `statedb.GetGlobal()` and `resolvedProcessProfile()` only for an instance never loaded or saved through `Storage`; on `errNoStateDB`, or with a nil handle the hook opens the profile's `state.db` with `statedb.Open` for its two queries and closes it, and it logs its own errors and never blocks or fails the start; `Instance.Start` calls it after the Antigravity fork, its last step that can fail; `Instance.StartWithMessage` calls it from a deferred call guarded by a local `spawned` flag, set once the Antigravity fork block after `tmuxSession.Start` succeeds, the order `Instance.Start` uses, and installed after the conductor delegation and after the `spawnedSince` return, so after that point only a `sendMessageWhenReady` error still fires the hook (`internal/session/instance.go`); and `Instance.restart` calls it inside the spawn-lock defer (`internal/session/instance_restart.go`); with a list due it starts the detached child and returns, and the child writes each list as a `messages` row of kind `notification`, with the Task ids in `ext_json` `aboutTasks`, and closes only the rows it claimed, one at a time; tests cover start with a message, a Codex start with the prompt in the command, a cross-harness start, a start that lost the race to a concurrent one (`spawnedSince`) and sends nothing, a conductor start with an empty message that sends one list from `Start`, a failed send after the spawn that still sends the lists once, a `Start` and a `StartWithMessage` whose Antigravity fork fails, or whose forked conversation never appears, that send nothing, a concurrent restart that sends one list, a `session restart --if-idle` that sends the lists once, and a child started for a non-default profile (R6)
- [ ] T092 [US5] Fail open Tasks first, then turn the deleted session's pending notifications `abandoned` through `StateDB.AbandonTaskNotificationsFor(recipient)` from T089, both through a new `session.RemovedSessionHook(db, profile, id)`, which returns the `(taskID, stateSeq)` pairs of the Tasks it failed for the caller to deliver as T080 says, set by `internal/messaging` at init and called from `session.SweepRemovedSession(db, profile, id)` in `internal/session/removed_session.go`; `CleanupRemovedSession` gains the `db` argument, its callers in `cmd/agent-deck`, `internal/ui/home.go` and `internal/ui/web_mutator.go` pass `Storage.GetDB()`, and `Storage.FinalizeRemovedSessions` and `Storage.ReconcileRemovedSessionSweeps` pass their handle and profile, so the hook never opens a second `state.db` handle; with a test for a TUI delete and a web delete with undo made final (R7; `data-model.md` `tasks.state_reason`, `task_notifications.status`)
- [ ] T093 [US5] Write the `pending_delete_sweep` record before anything is torn down, and abort the delete with undo when `MarkPendingDeleteSweep` fails instead of logging a warning and deleting: every TUI command in `internal/ui/home_lifecycle.go` that emits `sessionDeletedMsg` calls it first, `deleteSession` before `inst.Kill()` and `removeSession` and `bulkRemoveErrored` before they emit, a bulk failure aborting only that id, and the web delete in `internal/ui/web_mutator.go` calls it before `inst.Kill()`; a failure reports the error with the session as it was, its worktrees in place and its row untouched, the TUI through a new `sweepErr` field of `sessionDeletedMsg`, separate from `killErr`, on which the handler returns before the list, the group tree and the undo stack are touched; the `sessionDeletedMsg` handler in `internal/ui/home.go` no longer writes the record, its reload-guard branch returns `h.clearPendingSweepCmd(msg.deletedID)` for an id not on the undo stack so a dropped message leaves no stale record, and for an id it cannot find it runs `CleanupRemovedSession` and `ClearPendingDeleteSweep` only when the id is not on the undo stack, so a repeated message never fails the Tasks of a delete that ctrl+z can still undo; and close the paths that leave neither the `instances` row nor the record while an undo is possible: `ReconcileRemovedSessionSweeps` in `internal/session/pending_delete_sweep.go` applies the owner rule to a live id too, skipping a record whose owner is this process or still running, and clears a record, live id or swept, only through a new `StateDB.DeleteMetaIfValue(key, value)` in `internal/statedb/statedb.go`, next to `DeleteMeta`, one `DELETE FROM metadata WHERE key = ? AND value = ?` with the owner read at list time, so a rewritten record survives, while `ClearPendingDeleteSweep` and `FinalizeRemovedSessions` clear only a record this process owns, through `DeleteMetaIfValue(key, pendingSweepOwner())`; and the TUI undo in `internal/ui/home.go` clears the record only once its save wrote the row, `saveInstancesWithForce` in `internal/ui/home_persist.go` returning an error from every path that skips the write as well as from `SaveWithGroups`, read by the undo through a new `forceSaveInstancesErr()` while `saveInstances` and `forceSaveInstances` stay void and discard it with `_ =`, so `errcheck` stays clean; and a `sessionRestoredMsg` that arrives during a reload follows the reload branch of `sessionCreatedMsg` instead of being dropped, since its entry is already off the undo stack: it appends the session to `h.instances`, saves through `forceSaveInstancesErr()`, clears the record only on success and calls `storageWatcher.TriggerReload()`, while a failed restore during a reload still returns `finalizeDeletesCmd` for its id, as the `msg.err` branch does; with tests in `internal/session/pending_delete_sweep_test.go` that a running owner's record on a live id and a rewritten record both survive the reconcile and that the finalize and undo clears leave another owner's record, and in `internal/ui` that a failed or skipped undo save keeps the record that an undo arriving during a reload restores the session and clears its record, and that a failed one finalizes the delete; `TestTUISuccessfulUndoThenMoveReconcileSweepsNothing` in `internal/ui/undo_sweep_followups_test.go` and the other tests that build `sessionDeletedMsg` by hand, in `hook_cleanup_async_test.go`, `removed_session_closed_test.go`, `undoable_delete_final_sweep_test.go` and `undoable_delete_sweep_test.go`, seed the record their command now writes (R5, R7)
- [ ] T094 [US5] Add the `session.started_by_message` event kind, keyed by the started session, with the `{sender_session_id, message_id, task_id}` payload, in `internal/messaging/events.go` (R12, C7)
- [ ] T095 [US5] Implement `--start-if-stopped` in `messaging.Send` in `internal/messaging/send.go`: `Instance.Start`, then `Bus.Commit` of `session.started_by_message` keyed by the started session with `{sender_session_id, message_id, task_id}` as soon as the start succeeds, then `intake.WaitReady`, then delivery, with the `intake_not_ready` log and `INTAKE_FAILED` on timeout; a failed `Instance.Start` commits no `session.started_by_message` event, fails the Task with the reason `agent session did not start` and returns `INTAKE_FAILED` (R4, R12; FR-008, FR-009; C7)

**Checkpoint**: every phase 1 story works, alone and together.

---

## Phase 8: Polish and cross-cutting concerns

- [ ] T096 [P] Document `task.state` and `session.started_by_message` in `docs/events.md` (R12)
- [ ] T097 [P] Add the CLI reference for `message`, `task`, `session card` and `session cards` in `skills/agent-deck/references/` (`contracts/cli.md`)
- [ ] T098 Run the full quickstart in a throwaway container and record each check's result in the PR description
- [ ] T099 Time the hook path and session start before and after in a container: a `PreToolUse` hook, a lifecycle hook with no `.sentinel-pending` marker, a Stop with no sentinel and a `session start` with no pending list, and record the numbers in the PR description, as upstream `AGENTS.md` asks for hot paths (R6, R10; `plan.md`, performance goals)
- [ ] T100 Run `make verify-docker` with every package of this feature and `self-check.sh` with `FULL_TESTS=1`, including the revert-check

## Requirement coverage

Every functional requirement of [`spec.md`](spec.md) maps to the tasks that test and build it.

| Requirement | Tasks |
| --- | --- |
| FR-001 | T025, T032 |
| FR-002 | T026, T038, T043 |
| FR-003 | T019, T032, T043, T044, T049 |
| FR-004 | T009, T010, T011, T018, T020, T021, T022, T023 |
| FR-005 | T012, T026, T070, T073 |
| FR-006 | T009, T027, T038 |
| FR-007 | T026, T037 |
| FR-008 | T023, T083, T095 |
| FR-009 | T083, T094, T095, T096 |
| FR-010 | T026, T032, T038 |
| FR-011 | T029, T040, T044, T056 |
| FR-012 | T033, T034, T035, T045, T046, T047, T048, T099 |
| FR-013 | T008, T017, T029, T040 |
| FR-014 | T017, T042, T084, T088 |
| FR-015 | T050, T054 |
| FR-016 | T077, T080, T081, T082, T090, T091, T092, T093 |
| FR-017 | T076, T086 |
| FR-018 | T004, T013, T026, T038 |
| FR-019 | T030, T041, T044 |
| FR-020 | T031, T040, T042 |
| FR-021 | T006, T015, T067, T069 |
| FR-022 | T059, T063, T064 |
| FR-023 | T044, T061, T069 |
| FR-024 | T058, T060, T061, T063, T065, T069 |
| FR-025 | T076, T086, T087 |
| FR-026 | T060, T063, T065, T066 |
| FR-027 | T062, T067, T087 |
| FR-028 | T060, T065, T086 |
| FR-029 | T004, T005, T006, T008, T013, T014, T015, T017 |
| FR-030 | T013, T014, T015, T016: no task adds a delete path |
| FR-031 | T070, T072 |
| FR-032 | T071, T074, T075, T097 |
| FR-033 | phase 2, no phase 1 task |
| FR-034 | phase 2, no phase 1 task |
| FR-035 | phase 2, no phase 1 task |
| FR-036 | phase 2, no phase 1 task |
| FR-037 | phase 2, no phase 1 task |
| FR-038 | phase 2, no phase 1 task |
| FR-039 | T077, T078, T079, T089, T090, T091 |
| FR-040 | phase 2, no phase 1 task |
| FR-041 | T004, T013, T028, T038, T039, T052, T055 |
| FR-042 | T012, T073 |
| FR-043 | T026, T050, T054, T057 |
| FR-044 | T026, T038 |

---

## Dependencies and execution order

### Phase dependencies

- **Setup (phase 1)**: no dependency.
- **Foundational (phase 2)**: needs Setup, and blocks every story.
- **US1 (phase 3)**: needs Foundational. It builds `Send`, `Transition` and `Notify`, which later stories extend.
- **US2 (phase 4)**: needs US1, because a reply goes through `Send` and `Transition`.
- **US3 (phase 5)**: needs US1. It is independent of US2.
- **US4 (phase 6)**: Foundational; T073 needs T038, because it swaps check 4 of `Send` to the card builder.
- **US5 (phase 7)**: needs US1 and US3, because the ETA scan joins `RunJobs`.
- **Polish (phase 8)**: needs every story it documents.

```mermaid
flowchart LR
    S[Setup] --> F[Foundational]
    F --> US1
    F --> US4
    US1 --> US2
    US1 --> US3
    US1 -. T073 needs T038 .-> US4
    US3 --> US5
    US2 --> P[Polish]
    US4 --> P
    US5 --> P
```

### Within each story

- Tests first, each failing before its implementation task starts.
- Tasks without `[P]` that share a file run in list order.
- Storage, then the `internal/messaging` logic, then the command in `cmd/agent-deck`, then the end-to-end test.

## Parallel examples

### Foundational

```text
T004, T005, T006, T007   migration tests, one file each
T009, T010, T011, T012   adapter tests, one file each
T020, T021   Claude and opencode adapters, while T022 runs the Codex spike
```

### User story 1

```text
T026 send checks, T029 state machine, T031 notifications, T032 CLI shape, T033, T034 and T035 sentinel
T027 and T028 follow T026, and T030 follows T029, in their files
```

### User stories 3 and 4 side by side

Once US1 is merged, US3 (push and `task wait`) and US4 (cards) touch different packages and can run in parallel, apart from T073, which edits `internal/messaging/send.go`.

## Implementation strategy

### MVP first

1. Setup and Foundational.
2. User story 1.
3. Stop and validate quickstart checks 1, 2 and 5 in a container.

### Pull request slices

Each slice is one problem and stays well under 200 files, as the upstream `AGENTS.md` requires.

1. **Storage and adapters**: phases 1 and 2.
2. **Tasks and messages**: phase 3, the MVP.
3. **Replies**: phase 4.
4. **Push targets and the Core daemon jobs**: phase 5.
5. **Agent Cards**: phase 6.
6. **Restarts, stops, ETA reminders and deletes**: phase 7.
7. **Docs**: phase 8, or folded into each slice it documents.

## Notes

- **The Codex spike (T022) can shrink the adapter table.** If `codex queue` cannot deliver into a running TUI, Codex has no Native intake until an adapter works, and Q8 already covers that case.
- **No task touches the changelog, the CI workflows, release files or `go.mod`.** Those stay with the upstream maintainers.
