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
- [ ] T002 [P] Add the error codes `INVALID_INPUT`, `MESSAGE_TOO_LARGE`, `NOT_AN_AGENT_SESSION`, `SESSION_STOPPED`, `CORE_DAEMON_REQUIRED`, `TASK_TERMINAL` and `CONTEXT_UNKNOWN` next to `ErrCodeNotFound` in `cmd/agent-deck/cli_utils.go` (`contracts/cli.md`, "New error codes")
- [ ] T003 [P] Create the empty packages `internal/intake`, `internal/messaging` and `internal/cards`, each with a `doc.go` that names its role from the plan's structure decision

---

## Phase 2: Foundational

**Purpose**: storage, ids and the delivery adapters every story needs.

**Blocks every user story.** No story phase starts before this phase is green.

### Tests for the foundation

- [ ] T004 [P] Write failing migration tests in `internal/statedb/messages_test.go` with `newTestDB(t)`: `Migrate()` creates `contexts` and `messages` with their indexes, and a second `Migrate()` changes nothing
- [ ] T005 [P] Write failing migration tests in `internal/statedb/tasks_test.go`: `Migrate()` creates `tasks`, `task_artifacts` and `task_notifications`, and a repeated `task_notifications` insert on the same key is a no-op, and a state reached twice gets two rows (`data-model.md` `task_notifications.task_id`, `task_notifications.recipient_session`, `task_notifications.state_seq`, `tasks.state_seq`)
- [ ] T006 [P] Write failing migration tests in `internal/statedb/push_test.go`: `Migrate()` creates `push_targets` and `push_deliveries` with their indexes, and one delivery exists per Push target per `state_seq` (`data-model.md` `push_deliveries.state_seq`)
- [ ] T007 [P] Write failing adapter tests in `internal/intake/claude_test.go` against a fake Claude socket server: one write gives a `transport_accepted` Receipt, and an `*send.Unavailable` gives a `failed` Receipt with no `tmux` fallback (R3, Q8)
- [ ] T008 [P] Write failing adapter tests in `internal/intake/opencode_test.go` against an `opencode api` stub: a reply whose `data.id` starts with `msg_`, with a matching `sessionID` and `delivery == "queue"`, is `transport_accepted`; any other reply is `failed` (R3)
- [ ] T009 [P] Write failing adapter tests in `internal/intake/codex_test.go` against a `codex queue` stub: exit code 0 is `transport_accepted`, any other exit is `failed`, and the child environment is built through `internal/childenv` (R3)
- [ ] T010 [P] Write failing tests in `internal/intake/adapter_test.go`: `For(inst)` returns no adapter for a shell session, a `pi` session and every tool not in the R3 table (C8)

### Implementation of the foundation

- [ ] T011 Add `contextsSchema`, `messagesSchema` and `migrateMessages(e execer)` in `internal/statedb/messages.go`, called from `Migrate()` in `internal/statedb/statedb.go`, with typed insert and read functions, history ordered by `(created_at, id)` (`data-model.md` `contexts.id`, `messages.kind`, `messages.role`, `messages.from_session`, `messages.task_id`, `messages.ext_json`, `messages.receipt`, `messages.receipt_detail`)
- [ ] T012 Add `tasksSchema`, `taskArtifactsSchema`, `taskNotificationsSchema` and `migrateTasks(e execer)` in `internal/statedb/tasks.go`, with typed insert and read functions (`data-model.md` `tasks.state`, `tasks.state_seq`, `tasks.state_reason`, `tasks.created_by_message_id`, `tasks.agent_session`, `tasks.client_session`, `tasks.eta`, `tasks.eta_notified_at`, `task_artifacts.parts_json`, `task_artifacts.inline_bytes`, `task_notifications.state_seq`, `task_notifications.status`)
- [ ] T013 Add `pushTargetsSchema`, `pushDeliveriesSchema` and `migratePush(e execer)` in `internal/statedb/push.go`, with typed insert and read functions (`data-model.md` `push_targets.argv_json`, `push_deliveries.id`, `push_deliveries.state_seq`, `push_deliveries.status`, `push_deliveries.attempts`, `push_deliveries.first_attempt_at`, `push_deliveries.next_attempt_at`)
- [ ] T014 Define the `Adapter` interface, the `Receipt` type with the `comms` state names and `For(inst *session.Instance) (Adapter, bool)` in `internal/intake/adapter.go` (R3)
- [ ] T015 [P] Implement the Claude adapter in `internal/intake/claude.go` over `send.ResolveClaudeSocketTarget`, holding `session.AcquireSendLock` for the write
- [ ] T016 [P] Implement the opencode adapter in `internal/intake/opencode.go` over `Instance.QueueOpenCodePrompt`, gated by `SupportsOpenCodeQueue`
- [ ] T017 Run the Codex spike from R3: start a Codex TUI in a container pane, call `codex queue --thread <CodexSessionID> --message <text>` without `--resume`, and record the result in `internal/intake/codex.go` as the adapter, or as a removal from the `For` table if delivery fails
- [ ] T018 Implement `Ready(ctx, inst)` for each adapter in `internal/intake/claude.go`, `internal/intake/opencode.go` and `internal/intake/codex.go`, and `WaitReady(ctx, inst)` polling every 500 ms for at most 60 seconds in `internal/intake/adapter.go` (R4)
- [ ] T019 Add the fake intake binaries the end-to-end tests use (a Claude socket server, an `opencode api` stub, a `codex queue` stub, a push command), each logging what it received to a file, in `internal/testutil/fakeintake/` (R15)
- [ ] T020 Add the A2A JSON encoders for Task, Message and Artifact, and the agent-deck to A2A state name map, in `internal/messaging/a2a.go` (`contracts/a2a-shapes.md`; `data-model.md` `tasks.state`)

**Checkpoint**: storage migrates, every adapter delivers or fails closed, and `make verify-docker` is green on `./internal/statedb/...` and `./internal/intake/...`.

---

## Phase 3: User story 1 - A Client session asks an Agent session for work and gets the result (P1) 🎯 MVP

**Goal**: a session sends a Message that creates a Task, the Agent session reports progress and a result, and the Client session gets one push per terminal or interrupted state.

**Independent test**: quickstart checks 1, 2 and 5. A plain Message reaches the fake Claude socket with nothing typed in the pane; a Task created with `--expect-result` ends in `TASK_STATE_COMPLETED` with one Artifact and one notification; each refusal leaves the `messages` and `tasks` row counts unchanged.

### Tests for user story 1

- [ ] T021 [P] [US1] Write failing tests for the `message send` checks in their contract order, one case per check, each asserting that no row was written, in `internal/messaging/send_test.go` (`contracts/cli.md`, checks 1 to 7)
- [ ] T022 [P] [US1] Write failing tests for the Task state machine in `internal/messaging/task_test.go`: every allowed move of the `data-model.md` state diagram passes, every move out of a terminal state fails with `TASK_TERMINAL` and changes nothing, and the first terminal report wins (FR-011, FR-013, Q4)
- [ ] T023 [P] [US1] Write failing tests for the Artifact limit in `internal/messaging/task_test.go`: the insert that makes the Task's sum pass the limit is refused, and a file part with a scheme other than `file://` or `https` is refused (`data-model.md` `task_artifacts.inline_bytes`, `task_artifacts.parts_json`)
- [ ] T024 [P] [US1] Write failing tests for notifications in `internal/messaging/notify_test.go`: a move to `working` sends nothing, a move to an interrupted or terminal state sends one `notification` Message to a running Client session, and that Message never joins the Task's history (C25; `data-model.md` `messages.kind`, `messages.task_id`)
- [ ] T025 [P] [US1] Write failing CLI tests in `cmd/agent-deck/message_cmd_test.go` and `cmd/agent-deck/task_cmd_test.go` for the success JSON, the `{success:false,error,code}` error shape and the exit codes (`contracts/cli.md`)
- [ ] T026 [P] [US1] Write a failing sentinel test in `internal/session/done_sentinel_test.go`: `task=<id>` before `summary=` is parsed, a sentinel without `task=` parses as today, and `summary=` still runs to the end of the line (R10)
- [ ] T027 [US1] Write a failing end-to-end test in `cmd/agent-deck/message_e2e_test.go` with real `tmux` and the T019 fakes that runs quickstart checks 1 and 2

### Implementation for user story 1

- [ ] T028 [US1] Implement the 64 KB text check, counting UTF-8 bytes and refusing, never cutting, in `internal/messaging/send.go` (FR-007; review rule 3)
- [ ] T029 [US1] Implement `messaging.Send` in `internal/messaging/send.go`: the seven checks in order, then the Message row and any Task row in one transaction through `withBusyRetry`, then delivery through `intake.For`, then the Receipt update (`data-model.md` `messages.receipt`, `tasks.created_by_message_id`, `tasks.client_session`; R5)
- [ ] T030 [US1] Implement `messaging.Transition(db, taskID, to, opts)` in `internal/messaging/task.go`, the one function every state change goes through, with the first-terminal-report-wins guard (`data-model.md` `tasks.state`)
- [ ] T031 [US1] Implement `AddArtifact` with the Task-wide limit and the scheme check in `internal/messaging/task.go` (`data-model.md` `task_artifacts.inline_bytes`, `task_artifacts.parts_json`)
- [ ] T032 [US1] Implement `messaging.Notify` in `internal/messaging/notify.go`, called by `Transition` after the commit, sending the push Message through the Client session's adapter for a running Client session (R5; `data-model.md` `messages.kind`)
- [ ] T033 [US1] Add the `message send` command, which parses flags, resolves the profile with `session.ResolveProfileForStorage` first and prints through `CLIOutput`, in `cmd/agent-deck/message_cmd.go`, registered in `cmd/agent-deck/main.go`
- [ ] T034 [US1] Add the `task` command with `get`, `working`, `complete` and `fail`, the Artifact flags `--artifact-file` and `--artifact-link`, in `cmd/agent-deck/task_cmd.go`, registered in `cmd/agent-deck/main.go`
- [ ] T035 [US1] Read the optional `task=` field in `ParseDoneSentinel` in `internal/session/done_sentinel.go`, and apply it through `messaging.Transition` from `detectDoneSentinel` in `cmd/agent-deck/hook_handler.go` and from the Codex hook path (R10)
- [ ] T036 [P] [US1] Add the help golden files `message.golden` and `task.golden`, whose text names `msg` as the separate ledger reader, in `cmd/agent-deck/testdata/goldens/` (R13)

**Checkpoint**: user story 1 works alone. This is the MVP, and its PR slice ends here.

---

## Phase 4: User story 2 - An Agent session asks a question back (P1)

**Goal**: the Agent session moves a Task to input required with a question, the Client session answers with a Message naming the Task, and the Task resumes.

**Independent test**: quickstart check 4. The reply returns the same Task as `TASK_STATE_WORKING` with a separate `receipt`, and `task get --history` lists the question and the reply in order.

### Tests for user story 2

- [ ] T037 [P] [US2] Write failing tests in `internal/messaging/send_test.go` for replies: a reply to `input_required` moves the Task to `working`, a reply to `submitted` or `working` changes no state, a reply to a terminal Task fails with `TASK_TERMINAL`, and a Context that differs from the Task's fails (FR-015, FR-043; `data-model.md` `messages.task_id`, `contexts.id`)
- [ ] T038 [P] [US2] Write failing tests in `internal/messaging/task_test.go` for history: it starts with the creating Message, then lists every Message whose `task_id` is the Task, ordered by `(created_at, id)`, and holds no notification (C24, C25)
- [ ] T039 [US2] Extend `cmd/agent-deck/message_e2e_test.go` with quickstart check 4

### Implementation for user story 2

- [ ] T040 [US2] Implement the reply path in `messaging.Send` in `internal/messaging/send.go`: the Task check, the Context match, and the move from `input_required` to `working` through `Transition` (`data-model.md` `messages.task_id`, `messages.context_id`)
- [ ] T041 [US2] Implement `History(db, taskID)` in `internal/messaging/task.go`, ordered by ULID (R2; `data-model.md` `tasks.created_by_message_id`)
- [ ] T042 [US2] Add `task input-required <id> --message <text>`, whose text joins the history as a `ROLE_AGENT` Message, and `task get --history`, in `cmd/agent-deck/task_cmd.go`
- [ ] T043 [US2] Add the `reply` case to the success JSON, which returns the named Task in its current state next to a separate `receipt`, in `cmd/agent-deck/message_cmd.go` (C21)

**Checkpoint**: stories 1 and 2 work together and alone.

---

## Phase 5: User story 3 - A Script client follows a Task without polling (P2)

**Goal**: a script with no session registers a Push target command, or blocks on `task wait`, and learns each terminal or interrupted state once.

**Independent test**: quickstart check 7. The fake push command records three runs with one `AGENTDECK_DELIVERY_ID`, 30 seconds and 1 minute apart, and `task get` shows the delivery as `delivered`.

### Tests for user story 3

- [ ] T044 [P] [US3] Write failing tests for the retry schedule as a pure function of the attempt number and the first attempt time, including the switch to `abandoned` after 24 hours, in `internal/messaging/push_test.go` (R9; `data-model.md` `push_deliveries.next_attempt_at`, `push_deliveries.status`)
- [ ] T045 [P] [US3] Write failing tests in `internal/messaging/push_test.go` for one run: no shell, the three environment variables, the Task JSON on standard input, exit code 0 as delivered, and a 30 second timeout as a failed attempt (R9; `data-model.md` `push_targets.argv_json`)
- [ ] T046 [P] [US3] Write failing tests in `internal/messaging/jobs_test.go` with `fakeclock`: `RunJobs` reruns a due delivery, runs once at start, and returns only after its goroutine stops when `ctx` is canceled (R8; review rule 4)
- [ ] T047 [P] [US3] Write failing tests for `task wait` in `cmd/agent-deck/task_cmd_test.go`: it returns on a listed state, re-reads `state.db` when a `task.state` frame is dropped, and exits non-zero on `--timeout` (R12)
- [ ] T048 [US3] Write a failing CLI test in `cmd/agent-deck/message_cmd_test.go` showing that `--push-cmd` with no running Core daemon fails with `CORE_DAEMON_REQUIRED` and records nothing, for `stale`, `unknown` and `absent` probe results (R8)

### Implementation for user story 3

- [ ] T049 [US3] Implement the delivery row per Push target per state, the first attempt after the commit in the command that changed the state, and the retry schedule, in `internal/messaging/push.go` (Q19; `data-model.md` `push_deliveries.id`, `push_deliveries.attempts`, `push_deliveries.first_attempt_at`)
- [ ] T050 [US3] Implement the run itself, with environment built through `internal/childenv` and no shell, in `internal/messaging/push.go` (R9)
- [ ] T051 [US3] Implement `messaging.RunJobs(ctx, db)` in `internal/messaging/jobs.go`, ticking every 5 seconds, plus `push_attempt_failed` and `push_abandoned` logs on `CompMessaging` (R8, R14)
- [ ] T052 [US3] Start `RunJobs` after `daemon.lock` is acquired in `daemonServe` in `cmd/agent-deck/daemon_cmd.go`, with its own cancel func, cancelled and joined through a `sync.WaitGroup` once `srv.Serve` returns for any reason, a `daemon stop` request included (R8)
- [ ] T053 [US3] Add the `daemon.Probe` check that accepts only `running` to `--push-cmd` in `cmd/agent-deck/message_cmd.go` and to `task push add` in `cmd/agent-deck/task_cmd.go` (R8)
- [ ] T054 [US3] Add the `task.state` event kind, committed with `Bus.Commit` by `Transition`, in `internal/messaging/events.go` (R12)
- [ ] T055 [US3] Add `task wait` and `task push add`, and the delivery `status` per Push target in `task get`, in `cmd/agent-deck/task_cmd.go` (`data-model.md` `push_deliveries.status`)

**Checkpoint**: a script follows a Task to its end with no session and no polling loop of its own.

---

## Phase 6: User story 4 - A Client discovers which sessions can take Messages (P2)

**Goal**: a Client lists the sessions that accept Messages, each with one Agent Card.

**Independent test**: quickstart check 8. `session card` prints one card with one skill, and a session whose Role has a blank `spec.description` is missing from `session cards`, while `session card` on it fails with an error naming `spec.description`.

### Tests for user story 4

- [ ] T056 [P] [US4] Write failing tests for `cards.Build(inst, posts)` in `internal/cards/build_test.go`: a Role card, a card with no Adopted Agent, no card without an adapter, and the error naming `spec.description` for a blank description (R11, C5, C14)
- [ ] T057 [P] [US4] Write failing CLI tests in `cmd/agent-deck/session_card_cmd_test.go`: one bad Role never fails `session cards` (C23)

### Implementation for user story 4

- [ ] T058 [US4] Implement `cards.Build` over `agents.LoadAll`, matching `spec.runtime.adoptedSessionId`, with `version` from the Role's `metadata.version` or `1`, in `internal/cards/build.go` (R11; `contracts/a2a-shapes.md`, Agent Card)
- [ ] T059 [US4] Use `cards.Build` as check 4 of `messaging.Send` in `internal/messaging/send.go`, so a target with no card is refused before any Task exists (C22; FR-042)
- [ ] T060 [US4] Add `session card` and `session cards` in `cmd/agent-deck/session_card_cmd.go`, dispatched from `cmd/agent-deck/session_cmd.go`
- [ ] T061 [P] [US4] Add the help golden files for both subcommands in `cmd/agent-deck/testdata/goldens/`

**Checkpoint**: discovery works alone, and `message send` refuses what discovery hides.

---

## Phase 7: User story 5 - Tasks stay truthful when sessions stop, restart, or run late (P3)

**Goal**: ETA reminders, cancel, the restart list, deletion, start if stopped, Core daemon catch-up and the catch-up list for a stopped Client session.

**Independent test**: quickstart checks 3 and 6, plus the ETA case: a Task with an ETA in the past gets one ETA Message from the Core daemon and reads as overdue, while its state does not move.

### Tests for user story 5

- [ ] T062 [P] [US5] Write failing tests in `internal/messaging/jobs_test.go`: an ETA Message is sent once and sets `eta_notified_at`, overdue is computed on read, and no timer moves a state (FR-017, FR-025; `data-model.md` `tasks.eta`, `tasks.eta_notified_at`)
- [ ] T063 [P] [US5] Write failing tests in `internal/messaging/startlists_test.go`: an Agent session with open Tasks gets one list on start, a Client session with pending notifications gets one list and the rows turn `delivered`, and a start with nothing pending sends nothing and costs one indexed query (R6; `data-model.md` `task_notifications.status`)
- [ ] T064 [P] [US5] Write failing tests in `internal/messaging/notify_test.go`: a stopped Client session gets a pending row and no start, a deleted Client session gets no row, and a `working` state never gets a row (C2; `data-model.md` `task_notifications.status`)
- [ ] T065 [P] [US5] Write failing tests in `internal/session/removed_session_test.go`: a final delete moves every open Task of that Agent session to `failed` with the reason `agent session deleted`, and drops that recipient's pending notifications (R7; `data-model.md` `tasks.state_reason`)
- [ ] T066 [P] [US5] Write failing tests in `internal/messaging/send_test.go` for start if stopped: a stopped target without the flag fails with `SESSION_STOPPED`, and a target that never reaches a ready intake within 60 seconds fails the Task with the reason `agent session did not start` (FR-008, FR-009; `data-model.md` `tasks.state_reason`)
- [ ] T067 [US5] Extend `cmd/agent-deck/message_e2e_test.go` with quickstart checks 3 and 6

### Implementation for user story 5

- [ ] T068 [US5] Add the ETA scan and the ETA Message to `RunJobs` in `internal/messaging/jobs.go`, with the `eta_message_sent` log, and the overdue flag in the A2A Task encoder in `internal/messaging/a2a.go` (`data-model.md` `tasks.eta`, `tasks.eta_notified_at`)
- [ ] T069 [US5] Accept `--eta` as RFC 3339 or a duration, behind the Core daemon check, in `cmd/agent-deck/message_cmd.go` (FR-025, FR-027)
- [ ] T070 [US5] Add `task cancel`, which moves the Task to `canceled` and sends the Agent session a Message, in `internal/messaging/task.go` and `cmd/agent-deck/task_cmd.go` (FR-014)
- [ ] T071 [US5] Write the pending row for a stopped Client session in `messaging.Notify` in `internal/messaging/notify.go` (`data-model.md` `task_notifications.task_id`, `task_notifications.recipient_session`, `task_notifications.state_seq`)
- [ ] T072 [US5] Implement `messaging.DeliverStartLists(inst)` in `internal/messaging/startlists.go`, run from a new `session.PostStartHook` that `internal/messaging` sets at init and that `Instance.Start`, `Instance.StartWithMessage` (`internal/session/instance.go`) and `restartRecorded` (`internal/session/instance_restart.go`) call; with a list due it starts one goroutine on a joined `WaitGroup` and returns, and a test covers `session restart --if-idle` holding the send lock (R6)
- [ ] T073 [US5] Fail open Tasks and drop pending notifications in `session.SweepRemovedSession(profile, id)` in `internal/session/removed_session.go`, with `Storage.FinalizeRemovedSessions` and `Storage.ReconcileRemovedSessionSweeps` passing their profile, and a test for an undoable TUI delete made final (R7; `data-model.md` `tasks.state_reason`)
- [ ] T074 [US5] Implement `--start-if-stopped` in `messaging.Send` in `internal/messaging/send.go`: `Instance.Start`, then `intake.WaitReady`, then delivery, with the `intake_not_ready` log on timeout (R4; FR-008)
- [ ] T075 [US5] Add the `session.started_by_message` event kind, committed with `Bus.Commit` and keyed by the started session, in `internal/messaging/events.go` (R12, C7)

**Checkpoint**: every phase 1 story works, alone and together.

---

## Phase 8: Polish and cross-cutting concerns

- [ ] T076 [P] Document `task.state` and `session.started_by_message` in `docs/events.md` (R12)
- [ ] T077 [P] Add the CLI reference for `message`, `task`, `session card` and `session cards` in `skills/agent-deck/references/` (`contracts/cli.md`)
- [ ] T078 Run the full quickstart in a throwaway container and record each check's result in the PR description
- [ ] T079 Run `make verify-docker` with every package of this feature and `self-check.sh` with `FULL_TESTS=1`, including the revert-check

---

## Dependencies and execution order

### Phase dependencies

- **Setup (phase 1)**: no dependency.
- **Foundational (phase 2)**: needs Setup, and blocks every story.
- **US1 (phase 3)**: needs Foundational. It builds `Send`, `Transition` and `Notify`, which later stories extend.
- **US2 (phase 4)**: needs US1, because a reply goes through `Send` and `Transition`.
- **US3 (phase 5)**: needs US1. It is independent of US2.
- **US4 (phase 6)**: needs Foundational only. T059 swaps check 4 of `Send` to the card builder, so it lands after T029.
- **US5 (phase 7)**: needs US1 and US3, because the ETA scan joins `RunJobs`.
- **Polish (phase 8)**: needs every story it documents.

```mermaid
flowchart LR
    S[Setup] --> F[Foundational]
    F --> US1
    F --> US4
    US1 --> US2
    US1 --> US3
    US1 --> US4
    US3 --> US5
    US2 --> P[Polish]
    US4 --> P
    US5 --> P
```

### Within each story

- Tests first, each failing before its implementation task starts.
- Storage, then the `internal/messaging` logic, then the command in `cmd/agent-deck`, then the end-to-end test.

## Parallel examples

### Foundational

```text
T004, T005, T006   migration tests, one file each
T007, T008, T009, T010   adapter tests, one file each
T015, T016   Claude and opencode adapters, while T017 runs the Codex spike
```

### User story 1

```text
T021 send checks, T022 and T023 state machine and Artifacts, T024 notifications, T025 CLI shape, T026 sentinel
```

### User stories 3 and 4 side by side

Once US1 is merged, US3 (push and `task wait`) and US4 (cards) touch different packages and can run in parallel, apart from T059, which edits `internal/messaging/send.go`.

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

- **The Codex spike (T017) can shrink the adapter table.** If `codex queue` cannot deliver into a running TUI, Codex has no Native intake until an adapter works, and Q8 already covers that case.
- **No task touches the changelog, the CI workflows, release files or `go.mod`.** Those stay with the upstream maintainers.
