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

- [ ] T001 Add the `CompMessaging = "messaging"` component constant next to `CompWatcher` in `internal/logging/logger.go` (R14)
- [ ] T002 [P] Add the constants for the new error codes `MESSAGE_TOO_LARGE`, `NOT_AN_AGENT_SESSION`, `SESSION_STOPPED`, `CORE_DAEMON_REQUIRED`, `TASK_TERMINAL`, `CONTEXT_UNKNOWN` and `INTAKE_FAILED`, plus `ErrCodeInvalidInput` for the reused `INVALID_INPUT`, next to `ErrCodeNotFound` in `cmd/agent-deck/cli_utils.go` (`contracts/cli.md`, "Error codes")
- [ ] T003 [P] Create the empty packages `internal/intake`, `internal/messaging` and `internal/cards`, each with a `doc.go` that names its role from the plan's structure decision

---

## Phase 2: Foundational

**Purpose**: storage, ids and the delivery adapters every story needs.

**Blocks every user story.** No story phase starts before this phase is green.

### Tests for the foundation

- [ ] T004 [P] Write failing migration tests in `internal/statedb/messages_test.go` with `newTestDB(t)`: `Migrate()` creates `contexts` and `messages` with their indexes, and a second `Migrate()` changes nothing
- [ ] T005 [P] Write failing migration tests in `internal/statedb/tasks_test.go`: `Migrate()` creates `tasks`, `task_artifacts` and `task_notifications`, a repeated `task_notifications` insert on the same key is a no-op, a state reached twice gets two rows, a new row keeps its `message_id` and starts with no attempts and a lease 30 seconds out, `ClaimTaskNotification` with a stale attempt count claims nothing, and `MarkTaskNotificationDelivered` closes one row (`data-model.md` `task_notifications.task_id`, `task_notifications.recipient_session`, `task_notifications.state_seq`, `task_notifications.message_id`, `task_notifications.attempts`, `task_notifications.next_attempt_at`, `tasks.state_seq`)
- [ ] T006 [P] Write failing migration tests in `internal/statedb/push_test.go`: `Migrate()` creates `push_targets` and `push_deliveries` with their indexes, one delivery exists per Push target per `state_seq`, `ClaimPushDelivery` with a stale attempt count claims nothing, and `RecordPushResult` writes nothing once the claim is stale (`data-model.md` `push_deliveries.state_seq`, `push_deliveries.attempts`)
- [ ] T007 [P] Write failing migration tests in `internal/statedb/sentinel_test.go`: `Migrate()` creates `sentinel_scans`, a repeated insert on the same key is a no-op, and a pending row turns `done` once (`data-model.md` `sentinel_scans.status`)
- [ ] T008 [P] Write failing adapter tests in `internal/intake/claude_test.go` against a fake Claude socket server: one write gives a `transport_accepted` Receipt, and an `*send.Unavailable` gives a `failed` Receipt with no `tmux` fallback (R3, Q8)
- [ ] T009 [P] Write failing adapter tests in `internal/intake/opencode_test.go` against an `opencode api` stub: a reply whose `data.id` starts with `msg_`, with a matching `sessionID` and `delivery == "queue"`, is `transport_accepted`; any other reply is `failed` (R3)
- [ ] T010 [P] Write failing adapter tests in `internal/intake/codex_test.go` against a `codex queue` stub: exit code 0 is `transport_accepted`, any other exit is `failed`, and the child environment is built through `internal/childenv` (R3)
- [ ] T011 [P] Write failing tests in `internal/intake/adapter_test.go`: `For(inst)` returns no adapter for a shell session, a `pi` session and every tool not in the R3 table (C8)

### Implementation of the foundation

- [ ] T012 Add `contextsSchema`, `messagesSchema` and `migrateMessages(e execer)` in `internal/statedb/messages.go`, called from `Migrate()` in `internal/statedb/statedb.go`, with typed insert and read functions, history ordered by `id` (`data-model.md` `contexts.id`, `messages.kind`, `messages.role`, `messages.from_session`, `messages.task_id`, `messages.ext_json`, `messages.receipt`, `messages.receipt_detail`)
- [ ] T013 Add `tasksSchema`, `taskArtifactsSchema`, `taskNotificationsSchema` and `migrateTasks(e execer)` in `internal/statedb/tasks.go`, with typed insert and read functions (`data-model.md` `tasks.state`, `tasks.state_seq`, `tasks.state_reason`, `tasks.created_by_message_id`, `tasks.agent_session`, `tasks.client_session`, `tasks.eta`, `tasks.eta_notified_at`, `task_artifacts.parts_json`, `task_artifacts.inline_bytes`, `task_notifications.state_seq`, `task_notifications.message_id`, `task_notifications.status`, `task_notifications.attempts`, `task_notifications.next_attempt_at`), plus `ClaimTaskNotification(taskID, recipient, stateSeq, seenAttempts, next)`, which bumps `attempts` and sets `next_attempt_at` only where the row is pending and `attempts` equals `seenAttempts`, and `MarkTaskNotificationDelivered(taskID, recipient, stateSeq)`
- [ ] T014 Add `pushTargetsSchema`, `pushDeliveriesSchema` and `migratePush(e execer)` in `internal/statedb/push.go`, with typed insert and read functions, `ClaimPushDelivery(id, seenAttempts, next)` on the same compare-and-set and `RecordPushResult(id, attempts, status, next, lastError)`, which writes only while `attempts` still equals the claim (`data-model.md` `push_targets.argv_json`, `push_deliveries.id`, `push_deliveries.state_seq`, `push_deliveries.status`, `push_deliveries.attempts`, `push_deliveries.first_attempt_at`, `push_deliveries.next_attempt_at`)
- [ ] T015 Add `sentinelScansSchema` and `migrateSentinel(e execer)` in `internal/statedb/sentinel.go`, with insert, list-pending and mark-done functions (`data-model.md` `sentinel_scans.session_id`, `sentinel_scans.transcript_path`, `sentinel_scans.offset`, `sentinel_scans.status`)
- [ ] T016 Define the `Adapter` interface, the `Receipt` type with the `comms` state names and `For(inst *session.Instance) (Adapter, bool)` in `internal/intake/adapter.go` (R3)
- [ ] T017 Move `resolveClaudeSocketTargetForInstance` from `cmd/agent-deck/session_send_transport.go` into `internal/session` as `ResolveClaudeSocketTarget(inst)`, beside `ClaudeConfigDirForSend`, and call it from `session send`, whose tests stay green; `internal/send` cannot hold it, because `internal/session` already imports it (R3; review rule 1)
- [ ] T018 [P] Implement the Claude adapter in `internal/intake/claude.go` over `session.ResolveClaudeSocketTarget`, holding `session.AcquireSendLock` for the write
- [ ] T019 [P] Implement the opencode adapter in `internal/intake/opencode.go` over `Instance.QueueOpenCodePrompt`, for Tool `opencode` gated by `SupportsOpenCodeQueue`, holding `session.AcquireSendLock` for the queue call (R3)
- [ ] T020 Run the Codex spike from R3: start a Codex TUI in a container pane, call `codex queue --thread <CodexSessionID> --message <text>` without `--resume`, and record the result in `internal/intake/codex.go` as the adapter, holding `session.AcquireSendLock` like the others, or as a removal from the `For` table if delivery fails
- [ ] T021 Implement `Ready(ctx, inst)` for each adapter in `internal/intake/claude.go`, `internal/intake/opencode.go` and `internal/intake/codex.go`, and `WaitReady(ctx, inst)` polling every 500 ms for at most 60 seconds in `internal/intake/adapter.go` (R4)
- [ ] T022 Add the fake intake binaries the end-to-end tests use (a Claude socket server, an `opencode api` stub, a `codex queue` stub, a push command), each logging what it received to a file, in `internal/testutil/fakeintake/` (R15)
- [ ] T023 Add the A2A JSON encoders for Task, Message and Artifact, and the agent-deck to A2A state name map, in `internal/messaging/a2a.go` (`contracts/a2a-shapes.md`; `data-model.md` `tasks.state`)

**Checkpoint**: storage migrates, every adapter delivers or fails closed, and `make verify-docker` is green on `./internal/statedb/...` and `./internal/intake/...`.

---

## Phase 3: User story 1 - A Client session asks an Agent session for work and gets the result (P1) 🎯 MVP

**Goal**: a session sends a Message that creates a Task, the Agent session reports progress and a result, and the Client session gets one push per terminal or interrupted state.

**Independent test**: quickstart checks 1, 2 and 5. A plain Message reaches the fake Claude socket with nothing typed in the pane; a Task created with `--expect-result` ends in `TASK_STATE_COMPLETED` with one Artifact and one notification; each refusal leaves the `messages` and `tasks` row counts unchanged.

### Tests for user story 1

- [ ] T024 [P] [US1] Write failing tests for the `message send` checks in their contract order, one case per check, each asserting that no row was written, in `internal/messaging/send_test.go` (`contracts/cli.md`, checks 1 to 7)
- [ ] T025 [US1] Write failing tests in `internal/messaging/send_test.go` for a failed intake: a plain Message whose delivery fails returns `INTAKE_FAILED` with the `message` and the `receipt`; a new Task moves to `failed` with the reason `delivery failed: <receipt detail>`, and the error carries `INTAKE_FAILED` with the Task id (`contracts/cli.md`; `data-model.md` `tasks.state_reason`)
- [ ] T026 [P] [US1] Write failing tests for the Task state machine in `internal/messaging/task_test.go`: every allowed move of the `data-model.md` state diagram passes, every move out of a terminal state fails with `TASK_TERMINAL` and changes nothing, and the first terminal report wins (FR-011, FR-013, Q4)
- [ ] T027 [US1] Write failing tests for the Artifact limit in `internal/messaging/task_test.go`: the insert that makes the Task's sum pass the limit is refused, and a file part with a scheme other than `file://` or `https` is refused (`data-model.md` `task_artifacts.inline_bytes`, `task_artifacts.parts_json`)
- [ ] T028 [P] [US1] Write failing tests for notifications in `internal/messaging/notify_test.go`: a move to `working` writes and sends nothing; a move to an interrupted or terminal state makes `Transition` write one pending `task_notifications` row, its `notification` Message and a lease 30 seconds out in the state change's transaction, and deliver nothing; `Notify`, run by the caller after the commit, claims the row, sends the Message to a running Client session and marks the row `delivered` on `transport_accepted`; a second `Notify` on the same attempt count sends nothing; a refused push leaves the row pending; and the Message never joins the Task's history (R5, C25; `data-model.md` `messages.kind`, `messages.task_id`, `task_notifications.message_id`, `task_notifications.attempts`, `task_notifications.status`)
- [ ] T029 [P] [US1] Write failing CLI tests in `cmd/agent-deck/message_cmd_test.go` and `cmd/agent-deck/task_cmd_test.go` for the success JSON, the `{success:false,error,code}` error shape and the exit codes (`contracts/cli.md`)
- [ ] T030 [P] [US1] Write a failing sentinel test in `internal/session/done_sentinel_test.go`: `task=<id>` before `summary=` is parsed, a sentinel without `task=` parses as today, and `summary=` still runs to the end of the line (R10)
- [ ] T031 [P] [US1] Write failing tests in `internal/session/transcript_done_scan_test.go` for `ScanTranscriptFromOffsetForDone(path, offset)`: it reads the first main-chain assistant record after `offset` and ignores later turns, reports pending when only a user record or nothing follows `offset`, and reports not pending for a missing file (R10; `data-model.md` `sentinel_scans.offset`)
- [ ] T032 [P] [US1] Write failing hook tests in `cmd/agent-deck/hook_handler_test.go`: a pending sentinel scan writes one `sentinel_scans` row with the transcript's byte size as `offset`, and the hook returns without waiting; the session's next lifecycle hook run drains it and applies the state; a drain that runs after turn N+1 landed still applies turn N's sentinel; a `PreToolUse` hook drains nothing; and a hook-applied state starts the detached `messaging deliver-pushes` child with `--profile` set to the resolved profile, tested on a non-default profile, instead of pushing in the hook (R10; `data-model.md` `sentinel_scans.offset`, `sentinel_scans.status`)
- [ ] T033 [US1] Write a failing end-to-end test in `cmd/agent-deck/message_e2e_test.go` with real `tmux` and the T022 fakes that runs quickstart checks 1 and 2

### Implementation for user story 1

- [ ] T034 [US1] Implement the 64 KB text check, counting UTF-8 bytes and refusing, never cutting, in `internal/messaging/send.go` (FR-007; review rule 3)
- [ ] T035 [US1] Implement `messaging.Send` in `internal/messaging/send.go`: the seven checks in order, then the Message row and any Task row in one transaction through `withBusyRetry`, then delivery through `intake.For`, then the Receipt update; a failed Receipt on a new Task moves it to `failed` through `Transition` and returns `INTAKE_FAILED` (`data-model.md` `messages.receipt`, `tasks.state_reason`, `tasks.created_by_message_id`, `tasks.client_session`; R5)
- [ ] T036 [US1] Implement `messaging.Transition(db, taskID, to, opts)` in `internal/messaging/task.go`, the one function every state change goes through, with the first-terminal-report-wins guard, writing the `task_notifications` rows with their `notification` Messages and the `push_deliveries` rows, each with a lease 30 seconds out, in the state change's transaction; it only writes and commits, and delivers nothing (R5; `data-model.md` `tasks.state`, `task_notifications.status`)
- [ ] T037 [US1] Implement `AddArtifact` with the Task-wide limit and the scheme check in `internal/messaging/task.go` (`data-model.md` `task_artifacts.inline_bytes`, `task_artifacts.parts_json`)
- [ ] T038 [US1] Implement `messaging.Notify` in `internal/messaging/notify.go`, run by the caller after `Transition` commits (the CLI inline, the hook and `notify-daemon` through the `deliver-pushes` child), claiming each pending row with `ClaimTaskNotification`, sending its Message through the Client session's adapter for a running Client session and closing it with `MarkTaskNotificationDelivered` on `transport_accepted` (R5; `data-model.md` `messages.kind`, `task_notifications.message_id`, `task_notifications.status`)
- [ ] T039 [US1] Add the `message send` command, which parses flags, resolves the profile with `session.ResolveProfileForStorage` first and prints through `CLIOutput`, in `cmd/agent-deck/message_cmd.go`, registered in `cmd/agent-deck/main.go`
- [ ] T040 [US1] Add the `task` command with `get`, `working`, `complete` and `fail`, the Artifact flags `--artifact-file` and `--artifact-link`, running `messaging.Notify` and the due Push target deliveries inline after each commit, in `cmd/agent-deck/task_cmd.go`, registered in `cmd/agent-deck/main.go`
- [ ] T041 [US1] Read the optional `task=` field in `ParseDoneSentinel` in `internal/session/done_sentinel.go`, and apply it through `messaging.Transition` from `detectDoneSentinel` in `cmd/agent-deck/hook_handler.go` and from the Codex hook path, writing a `sentinel_scans` row with the transcript's byte size as `offset` instead of waiting when the scan is pending (R10)
- [ ] T042 [US1] Implement `ScanTranscriptFromOffsetForDone(path, offset)` in `internal/session/transcript_done_scan.go`, reading the first main-chain assistant record after `offset` and reporting pending until one is written (R10; `data-model.md` `sentinel_scans.offset`)
- [ ] T043 [US1] Implement `messaging.DrainSentinelScans(db)` in `internal/messaging/sentinel.go` over `ScanTranscriptFromOffsetForDone`, the one drain with no freshness window, with a `sentinel_drain_failed` log, called from each lifecycle hook run after the `PreToolUse` early return in `cmd/agent-deck/hook_handler.go` and from `cmd/agent-deck/notify_daemon_cmd.go` beside its `TransitionDaemon`, either of which starts the `deliver-pushes` child for a state it applies (R10; `data-model.md` `sentinel_scans.status`)
- [ ] T044 [US1] Add the hidden `messaging` command with `deliver-pushes --profile <resolved> <task-id>`, which sends a Task's pending notifications and runs its due Push target deliveries, and start it detached with an environment built through `internal/childenv` from the hook path and `notify-daemon`, with a `delivery_child_start_failed` log when the start fails, in `cmd/agent-deck/messaging_cmd.go`, registered in `cmd/agent-deck/main.go` (R9, R10, R14)
- [ ] T045 [P] [US1] Add the help golden files `message.golden` and `task.golden`, whose text names `msg` as the separate ledger reader, in `cmd/agent-deck/testdata/goldens/` (R13)

**Checkpoint**: user story 1 works alone. This is the MVP, and its PR slice ends here.

---

## Phase 4: User story 2 - An Agent session asks a question back (P1)

**Goal**: the Agent session moves a Task to input required with a question, the Client session answers with a Message naming the Task, and the Task resumes.

**Independent test**: quickstart check 4. The reply returns the same Task as `TASK_STATE_WORKING` with a separate `receipt`, and `task get --history` lists the question and the reply in order.

### Tests for user story 2

- [ ] T046 [P] [US2] Write failing tests in `internal/messaging/send_test.go` for replies: a reply to `input_required` moves the Task to `working`, a reply to `submitted` or `working` changes no state, a reply to a terminal Task fails with `TASK_TERMINAL`, and a Context that differs from the Task's fails (FR-015, FR-043; `data-model.md` `messages.task_id`, `contexts.id`)
- [ ] T047 [US2] Write failing tests in `internal/messaging/send_test.go` for a failed reply: the intake refuses it, the error carries `INTAKE_FAILED`, and the Task stays in `input_required` (`contracts/cli.md`)
- [ ] T048 [P] [US2] Write failing tests in `internal/messaging/task_test.go` for history: it starts with the creating Message, then lists every Message whose `task_id` is the Task, ordered by `id`, and holds no notification (R2, C24, C25)
- [ ] T049 [US2] Extend `cmd/agent-deck/message_e2e_test.go` with quickstart check 4

### Implementation for user story 2

- [ ] T050 [US2] Implement the reply path in `messaging.Send` in `internal/messaging/send.go`: the Task check, the Context match, and the move from `input_required` to `working` through `Transition` only once the reply's Receipt is `transport_accepted` (`contracts/cli.md`; `data-model.md` `messages.task_id`, `messages.context_id`)
- [ ] T051 [US2] Implement `History(db, taskID)` in `internal/messaging/task.go`, ordered by `id` (R2; `data-model.md` `tasks.created_by_message_id`)
- [ ] T052 [US2] Add `task input-required <id> --message <text>`, whose text joins the history as a `ROLE_AGENT` Message, and `task get --history`, in `cmd/agent-deck/task_cmd.go`
- [ ] T053 [US2] Add the `reply` case to the success JSON, which returns the named Task in its current state next to a separate `receipt`, in `cmd/agent-deck/message_cmd.go` (C21)

**Checkpoint**: stories 1 and 2 work together and alone.

---

## Phase 5: User story 3 - A Script client follows a Task without polling (P2)

**Goal**: a script with no session registers a Push target command, or blocks on `task wait`, and learns each terminal or interrupted state once.

**Independent test**: quickstart check 7. The fake push command records three runs with one `AGENTDECK_DELIVERY_ID`, 30 seconds and 1 minute apart, and `task get` shows the delivery as `delivered`.

### Tests for user story 3

- [ ] T054 [P] [US3] Write failing tests for the retry schedule as a pure function of the attempt number and the first attempt time, including the switch to `abandoned` after 24 hours, in `internal/messaging/push_test.go` (R9; `data-model.md` `push_deliveries.next_attempt_at`, `push_deliveries.status`)
- [ ] T055 [US3] Write failing tests in `internal/messaging/push_test.go` for one run: no shell, the three environment variables, the Task JSON on standard input, exit code 0 as delivered, and a 30 second timeout as a failed attempt (R9; `data-model.md` `push_targets.argv_json`)
- [ ] T056 [P] [US3] Write failing tests in `internal/messaging/jobs_test.go` with `fakeclock`: `RunJobs` reruns a due delivery, runs once at start, and returns only after its goroutine stops when `ctx` is canceled (R8; review rule 4)
- [ ] T057 [P] [US3] Write failing tests for `task wait` in `cmd/agent-deck/task_cmd_test.go`: it returns on a listed state, re-reads `state.db` when a `task.state` frame is dropped, and exits non-zero on `--timeout` (R12)
- [ ] T058 [US3] Write a failing CLI test in `cmd/agent-deck/message_cmd_test.go` showing that `--push-cmd` with no running Core daemon fails with `CORE_DAEMON_REQUIRED` and records nothing, for `stale`, `unknown` and `absent` probe results (R8)

### Implementation for user story 3

- [ ] T059 [US3] Implement the delivery row per Push target per state, the first attempt after the commit in the command that changed the state, each attempt claimed with `ClaimPushDelivery` and closed with `RecordPushResult`, and the retry schedule, in `internal/messaging/push.go` (Q19; `data-model.md` `push_deliveries.id`, `push_deliveries.attempts`, `push_deliveries.first_attempt_at`)
- [ ] T060 [US3] Implement the run itself, with environment built through `internal/childenv` and no shell, in `internal/messaging/push.go` (R9)
- [ ] T061 [US3] Implement `messaging.RunJobs(ctx, db)` in `internal/messaging/jobs.go`, ticking every 5 seconds, plus `push_attempt_failed` and `push_abandoned` logs on `CompMessaging` (R8, R14)
- [ ] T062 [US3] Open the resolved profile's `state.db` with `statedb.Open` after `daemon.lock` is acquired in `daemonServe` in `cmd/agent-deck/daemon_cmd.go`, then start `RunJobs` with its own cancel func; once `srv.Serve` returns for any reason, a `daemon stop` request included, cancel and join it through a `sync.WaitGroup` and close the database, before every exit call rather than in a defer, because `exitCLI` skips defers (R8; review rule 4)
- [ ] T063 [US3] Add the `daemon.Probe` check that accepts only `running` to `--push-cmd` in `cmd/agent-deck/message_cmd.go` and to `task push add` in `cmd/agent-deck/task_cmd.go` (R8)
- [ ] T064 [US3] Add the `task.state` event kind, committed with `Bus.Commit` by `Transition`, in `internal/messaging/events.go` (R12)
- [ ] T065 [US3] Add `task wait` and `task push add`, and the delivery `status` per Push target in `task get`, in `cmd/agent-deck/task_cmd.go` (`data-model.md` `push_deliveries.status`)

**Checkpoint**: a script follows a Task to its end with no session and no polling loop of its own.

---

## Phase 6: User story 4 - A Client discovers which sessions can take Messages (P2)

**Goal**: a Client lists the sessions that accept Messages, each with one Agent Card.

**Independent test**: quickstart check 8. `session card` prints one card with one skill, and a session whose Role has a blank `spec.description` is missing from `session cards`, while `session card` on it fails with an error naming `spec.description`.

### Tests for user story 4

- [ ] T066 [P] [US4] Write failing tests for `cards.Build(inst, defs)` in `internal/cards/build_test.go`: a Role card; a card with no Adopted Agent; no card without an adapter; the error naming `spec.description` for a blank description; the error naming the file for a matched Definition with a `LoadError`; the error naming the Role for a `spec.role` whose Role is not loaded; a title card plus one `card_definition_unreadable` log per file for an `agent.yaml` that is not YAML; and every error carries the text that `session card` and `message send` print under `NOT_AN_AGENT_SESSION` (R11, C5, C14)
- [ ] T067 [P] [US4] Write failing CLI tests in `cmd/agent-deck/session_card_cmd_test.go`: one bad Role never fails `session cards` (C23)

### Implementation for user story 4

- [ ] T068 [US4] Implement `cards.Build` over `agents.LoadAll`, matching `spec.runtime.adoptedSessionId` in Definitions with a `LoadError` too, with `version` from the Role's `metadata.version` or `1`, in `internal/cards/build.go` (R11; `contracts/a2a-shapes.md`, Agent Card)
- [ ] T069 [US4] Use `cards.Build` as check 4 of `messaging.Send` in `internal/messaging/send.go`, so a target with no card is refused before any Task exists, and every build error is refused with `NOT_AN_AGENT_SESSION` and the builder's text (C22; FR-042; R11)
- [ ] T070 [US4] Add `session card` and `session cards` in `cmd/agent-deck/session_card_cmd.go`, dispatched from `cmd/agent-deck/session_cmd.go`
- [ ] T071 [P] [US4] Add the help golden files for both subcommands in `cmd/agent-deck/testdata/goldens/`

**Checkpoint**: discovery works alone, and `message send` refuses what discovery hides.

---

## Phase 7: User story 5 - Tasks stay truthful when sessions stop, restart, or run late (P3)

**Goal**: ETA reminders, cancel, the restart list, deletion, start if stopped, Core daemon catch-up and the catch-up list for a stopped Client session.

**Independent test**: quickstart checks 3 and 6, plus the ETA case: a Task with an ETA in the past gets one ETA Message from the Core daemon and reads as overdue, while its state does not move.

### Tests for user story 5

- [ ] T072 [P] [US5] Write failing tests in `internal/messaging/jobs_test.go`: an ETA Message is sent once and sets `eta_notified_at`, overdue is computed on read, and no timer moves a state (FR-017, FR-025; `data-model.md` `tasks.eta`, `tasks.eta_notified_at`)
- [ ] T073 [P] [US5] Write failing tests in `internal/messaging/startlists_test.go`: an Agent session with open Tasks gets one list on start, leaving out a Task whose creating Message has no `transport_accepted` Receipt; a Client session with pending notifications gets one list, claimed with `ClaimTaskNotification`, and the rows turn `delivered`; a push that claimed a row first keeps it out of the list; a start with nothing pending sends nothing and costs two indexed queries; and a `session restart --if-idle` sends the lists once (R6; `data-model.md` `task_notifications.attempts`, `task_notifications.status`)
- [ ] T074 [P] [US5] Write failing tests in `internal/messaging/notify_test.go`: a stopped Client session gets a pending row and no start, a deleted Client session gets no row, and a `working` state never gets a row (C2; `data-model.md` `task_notifications.status`)
- [ ] T075 [US5] Write failing tests in `internal/messaging/jobs_test.go` with `fakeclock`: `RunJobs` retries a pending `task_notifications` row of a running Client session on the R9 schedule, stops 24 hours after `created_at` with the row still pending, and never starts a stopped Client session (R5, C2; `data-model.md` `task_notifications.attempts`, `task_notifications.next_attempt_at`)
- [ ] T076 [P] [US5] Write failing tests in `internal/session/removed_session_test.go` and `internal/messaging/removed_test.go`: a final delete runs `session.RemovedSessionHook` once with the profile and id and an undone delete never runs it; the `internal/messaging` hook moves every open Task of that Agent session to `failed` with the reason `agent session deleted`, and drops that recipient's pending notifications (R7; `data-model.md` `tasks.state_reason`)
- [ ] T077 [US5] Write failing tests in `internal/messaging/jobs_test.go`: a job pass fails the open Tasks whose Agent session is missing from `instances`, skips an id with a live `pending_delete_sweep` record, and drains pending `sentinel_scans` (R7, R10; `data-model.md` `tasks.state_reason`)
- [ ] T078 [P] [US5] Write failing tests in `internal/messaging/send_test.go` for start if stopped: a stopped target without the flag fails with `SESSION_STOPPED`, and a target that never reaches a ready intake within 60 seconds fails the Task with the reason `agent session did not start` and returns `INTAKE_FAILED` with the Task id (FR-008, FR-009; `data-model.md` `tasks.state_reason`)
- [ ] T079 [US5] Extend `cmd/agent-deck/message_e2e_test.go` with quickstart checks 3 and 6

### Implementation for user story 5

- [ ] T080 [US5] Add the ETA scan and the ETA Message to `RunJobs` in `internal/messaging/jobs.go`, with the `eta_message_sent` log, and the overdue flag in the A2A Task encoder in `internal/messaging/a2a.go` (`data-model.md` `tasks.eta`, `tasks.eta_notified_at`)
- [ ] T081 [US5] Accept `--eta` as RFC 3339 or a duration, behind the Core daemon check, in `cmd/agent-deck/message_cmd.go` (FR-025, FR-027)
- [ ] T082 [US5] Add `task cancel`, which moves the Task to `canceled` and sends the Agent session a Message, in `internal/messaging/task.go` and `cmd/agent-deck/task_cmd.go` (FR-014)
- [ ] T083 [US5] Skip the push attempt for a stopped Client session in `messaging.Notify` in `internal/messaging/notify.go`, leaving the row pending and starting nothing (C2; `data-model.md` `task_notifications.status`)
- [ ] T084 [US5] Add the notification retry, claimed with `ClaimTaskNotification`, the deleted-session sweep, which skips any id with a live `pending_delete_sweep` record as `ReconcileRemovedSessionSweeps` does, and the sentinel drain to `RunJobs` in `internal/messaging/jobs.go`, with `notification_retry_failed` and `notification_retry_stopped` logs on `CompMessaging` (R5, R7, R8, R10; `data-model.md` `task_notifications.attempts`, `task_notifications.next_attempt_at`)
- [ ] T085 [US5] Implement `messaging.DeliverStartLists(profile, id)` in `internal/messaging/startlists.go` and the hidden `messaging deliver-start-lists --profile <resolved> <id>` in `cmd/agent-deck/messaging_cmd.go`, run from a new `session.PostStartHook` that `internal/messaging` sets at init; `Instance.Start` calls it after the Antigravity fork, its last step that can fail, `Instance.StartWithMessage` from a deferred call guarded by `startErr == nil` (`internal/session/instance.go`), and `Instance.restart` inside the spawn-lock defer (`internal/session/instance_restart.go`); with a list due it starts the detached child and returns; tests cover start with a message, a Codex start with the prompt in the command, a cross-harness start, a failed Antigravity fork that sends nothing, a concurrent restart that sends one list, a `session restart --if-idle` that sends the lists once, and a child started for a non-default profile (R6)
- [ ] T086 [US5] Fail open Tasks and drop pending notifications through a new `session.RemovedSessionHook`, set by `internal/messaging` at init and called from `session.SweepRemovedSession(profile, id)` in `internal/session/removed_session.go`, with `Storage.FinalizeRemovedSessions` and `Storage.ReconcileRemovedSessionSweeps` passing their profile, and a test for an undoable TUI delete made final (R7; `data-model.md` `tasks.state_reason`)
- [ ] T087 [US5] Implement `--start-if-stopped` in `messaging.Send` in `internal/messaging/send.go`: `Instance.Start`, then `intake.WaitReady`, then delivery, with the `intake_not_ready` log and `INTAKE_FAILED` on timeout (R4; FR-008)
- [ ] T088 [US5] Add the `session.started_by_message` event kind, committed with `Bus.Commit` and keyed by the started session, in `internal/messaging/events.go` (R12, C7)

**Checkpoint**: every phase 1 story works, alone and together.

---

## Phase 8: Polish and cross-cutting concerns

- [ ] T089 [P] Document `task.state` and `session.started_by_message` in `docs/events.md` (R12)
- [ ] T090 [P] Add the CLI reference for `message`, `task`, `session card` and `session cards` in `skills/agent-deck/references/` (`contracts/cli.md`)
- [ ] T091 Run the full quickstart in a throwaway container and record each check's result in the PR description
- [ ] T092 Run `make verify-docker` with every package of this feature and `self-check.sh` with `FULL_TESTS=1`, including the revert-check

---

## Dependencies and execution order

### Phase dependencies

- **Setup (phase 1)**: no dependency.
- **Foundational (phase 2)**: needs Setup, and blocks every story.
- **US1 (phase 3)**: needs Foundational. It builds `Send`, `Transition` and `Notify`, which later stories extend.
- **US2 (phase 4)**: needs US1, because a reply goes through `Send` and `Transition`.
- **US3 (phase 5)**: needs US1. It is independent of US2.
- **US4 (phase 6)**: Foundational; T069 needs T035, because it swaps check 4 of `Send` to the card builder.
- **US5 (phase 7)**: needs US1 and US3, because the ETA scan joins `RunJobs`.
- **Polish (phase 8)**: needs every story it documents.

```mermaid
flowchart LR
    S[Setup] --> F[Foundational]
    F --> US1
    F --> US4
    US1 --> US2
    US1 --> US3
    US1 -. T069 needs T035 .-> US4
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
T008, T009, T010, T011   adapter tests, one file each
T018, T019   Claude and opencode adapters, while T020 runs the Codex spike
```

### User story 1

```text
T024 send checks, T026 state machine, T028 notifications, T029 CLI shape, T030, T031 and T032 sentinel
T025 and T027 follow T024 and T026 in their files
```

### User stories 3 and 4 side by side

Once US1 is merged, US3 (push and `task wait`) and US4 (cards) touch different packages and can run in parallel, apart from T069, which edits `internal/messaging/send.go`.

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

- **The Codex spike (T020) can shrink the adapter table.** If `codex queue` cannot deliver into a running TUI, Codex has no Native intake until an adapter works, and Q8 already covers that case.
- **No task touches the changelog, the CI workflows, release files or `go.mod`.** Those stay with the upstream maintainers.
