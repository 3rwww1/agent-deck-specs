# Implementation plan: Session-to-session messaging

**Branch**: `001-session-messaging-design` | **Date**: 2026-12-01 | **Spec**: [`spec.md`](spec.md)

**Input**: feature specification from `specs/001-session-messaging/spec.md`, decisions Q1-Q27 and C1-C27 in [`decisions.md`](../../decisions.md).

## Summary

Phase 1 adds a native Task core to agent-deck: sessions send Messages to each other through each tool's Native intake (the Claude socket, the opencode queue, `codex queue`), never by typing into a pane, and a Message can create a Task that the Client follows to a result. Tasks, Messages, Contexts, Artifacts and Push targets live in new tables of the per-profile `state.db`. The Core daemon runs ETA reminders, push and notification retries, pending sentinel scans and the deleted-session sweep. Phase 2 serves the same Task core as an A2A 1.0.1 server on `agent-deck web` and is designed later; this plan settles phase 1 and names the phase 2 spikes only.

## Technical context

**Language/Version**: Go 1.26.11, the version in the agent-deck `go.mod`.

**Primary dependencies**: only modules already in `go.mod`: `modernc.org/sqlite` for `state.db`, the standard `flag` package for commands, `log/slog` through `internal/logging`. No new module (upstream `AGENTS.md`: `go.mod` changes need a yes first).

**Storage**: eight new tables in `state.db`, added with the `migrateXxx` pattern of `internal/statedb` (R1).

**Testing**: `go test` with the race detector, inside containers only, through `make verify-docker` and `self-check.sh` with `FULL_TESTS=1`. End-to-end tests use a real `tmux` in the container and fake tool binaries for each Native intake (R15).

**Target platform**: Linux and macOS, the platforms agent-deck ships for.

**Project type**: one Go binary with a CLI, a TUI, a web server and daemons.

**Performance goals**: a `message send` with nothing to start adds two `state.db` writes to today's send path, the record transaction and the Receipt update, plus the Agent Card build and one intake call, and the Core daemon probe when `--eta` or `--push-cmd` is set. A session start with no pending list costs two indexed queries (R6). A Stop hook never waits on a transcript or a Push target (R9, R10). A hook run opens `state.db` only when it has a sentinel with `task=` to apply, a pending scan to record, or the session's `.sentinel-pending` marker file; every other hook run adds one `stat` and opens no database (R10).

**Constraints**: 64 KB per Message and 64 KB of inline Artifact content per Task (FR-007, FR-019). 60 seconds to wait for a started session's intake (FR-008). Push retries stop 24 hours after the first attempt (FR-024).

**Scale/scope**: one profile on one host in phase 1 (FR-002). Tens of sessions and thousands of Tasks per profile, kept forever (FR-030); every query reads by indexed id, session or Task.

No item is left as NEEDS CLARIFICATION. The two unknowns, Codex queue delivery into a running TUI and the A2A conformance kit with a path base address, are spikes in [`research.md`](research.md) (R3, R16) and do not block the design.

## Confirmed design calls

The project owner confirmed these calls on top of `decisions.md`, and kept the existing rules around them:

- **Lifecycle operations never wait on delivery.** A Stop hook hands its pushes to the detached `agent-deck messaging deliver-pushes` child, which is how the plan reads Q19 (R9). A session start hands its catch-up lists to the detached `agent-deck messaging deliver-start-lists` child (R6).
- **The Core daemon retries a refused push to a running Client session.** It follows the R9 schedule for at most 24 hours. A refused state-change push then waits for the next start's catch-up list, and an ETA notice row, which no list carries, turns `abandoned`. The Core daemon never starts a stopped Client session (R5).
- **A Client session stopped when the Core daemon handles a passed ETA gets no ETA Message; the Task reads as overdue either way.** The Core daemon sends the ETA Message at its next pass after the ETA, or at its own catch-up when it starts, to a Client session running at that moment, and sends nothing when a stopped Client session next starts (C27, FR-025, R8).
- **The restart list and the Receipt rules stay as R5 and R6 state them.** No call changes what a list names or when a delivery counts as accepted.

## Constitution check

*Gate: must pass before Phase 0 research, re-checked after Phase 1 design.*

The specs repo's `.specify/memory/constitution.md` is still the blank template. The gates below come from the agent-deck upstream `AGENTS.md`, the rules every pull request there is reviewed against.

| Gate | Plan | Status |
|---|---|---|
| Tests run only inside a container | R15: `make verify-docker`, `self-check.sh`, fake tool binaries | Pass |
| Tests fail first, with a revert-check | every task in `tasks.md` starts with its failing test | Pass |
| Errors lowercase, wrapped with `%w` | new error codes in [`contracts/cli.md`](contracts/cli.md); messages follow the rule | Pass |
| Logging through `internal/logging` | new `CompMessaging` component, snake_case events (R14) | Pass |
| Child env through `internal/childenv` | Push target commands, `codex queue` and the detached delivery children (R3, R6, R9) | Pass |
| New config keys documented | none planned; Core daemon jobs need no key | Pass |
| Review rule 1, fix the siblings | one start-list hook in the three start methods every path uses (R6); one delete hook (R7) | Pass |
| Review rule 2, resolve the profile first | every command calls `session.ResolveProfileForStorage` before opening `state.db` | Pass |
| Review rule 3, no byte cuts on display text | the 64 KB check counts UTF-8 bytes and refuses, never cuts; list Messages use `truncateWidth` | Pass |
| Review rule 4, join what you start | `daemonServe` cancels and joins the job goroutine before every exit call (R8); start lists and hook-path pushes run in detached child processes, so no goroutine outlives a command (R6, R9) | Pass |
| Startup and hook hot paths timed before and after | a start gains two indexed queries and never waits on delivery (R6); a hook run with no work adds one `stat` (R10); both are timed before and after in the PR | Pass |
| No changes to `CHANGELOG.md`, `.github/`, release files or `go.mod` | none needed | Pass |
| One problem per PR, under 200 files | phase 1 splits into the PR slices of `tasks.md` | Pass |

**Re-check after Phase 1 design:** pass. The data model adds tables only, and every contract reuses the existing `CLIOutput` error shape. No violation to justify.

## Project structure

### Documentation (this feature)

```text
specs/001-session-messaging/
├── spec.md
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── cli.md           # Phase 1
│   └── a2a-shapes.md    # Phase 1
├── checklists/
└── tasks.md             # /speckit-tasks
```

### Source code (agent-deck repository root)

```text
internal/
├── statedb/
│   ├── messages.go           # new: contexts, messages tables and queries
│   ├── tasks.go              # new: tasks, task_artifacts, task_notifications
│   ├── statedb.go            # changed: SetMetaUnless, DeleteMetaIfValue (R5)
│   ├── push.go               # new: push_targets, push_deliveries
│   └── sentinel.go           # new: sentinel_scans
├── intake/                   # new: Native intake adapters (R3, R4)
│   ├── adapter.go
│   ├── deliver.go            # DeliverTimeout bound on every delivery (R9)
│   ├── claude.go
│   ├── opencode.go
│   └── codex.go
├── messaging/                # new: send, Task state machine, notifications, start lists
│   ├── send.go
│   ├── task.go
│   ├── notify.go
│   ├── startlists.go
│   ├── sentinel.go           # sentinel_scans drain (R10)
│   ├── push.go
│   ├── jobs.go               # Core daemon job loop (R8)
│   ├── events.go             # task.state and session.started_by_message kinds (R12)
│   └── a2a.go                # A2A JSON encoders
├── cards/                    # new: Agent Card builder (R11)
├── session/                  # changed: start and delete hooks, Claude socket target lookup, sentinel parser and scan, OutputInOwnGroup (R9), one token per delete and one pending delete per id, a retry list of clears and finalizes per profile, reconcile keeps live owners' records, FindSessionProfile in profile_lookup.go (R5, R7)
├── ui/                       # changed: a delete with undo aborts when its sweep record fails or another delete of the id is pending, an undo, TUI or web, clears it only after its save and puts the entry back when the save fails (R5, R7)
├── web/                      # changed: a delete refused by a pending delete answers 409 PENDING_DELETE (R7)
├── logging/                  # changed: CompMessaging
└── testutil/fakeintake/      # new: fake Native intake binaries for tests (R15)
cmd/agent-deck/
├── message_cmd.go            # new: message send
├── task_cmd.go               # new: task group
├── messaging_cmd.go          # new: hidden deliver-start-lists and deliver-pushes
├── session_card_cmd.go       # new: session card, session cards
├── daemon_cmd.go             # changed: starts the job loop
├── hook_handler.go           # changed: sentinel with task=, session sentinel drain, deliver-pushes child start
├── codex_hooks_cmd.go        # changed: sentinel with task= in handleCodexNotify, deliver-pushes child start
└── testdata/goldens/         # new help goldens
docs/events.md                # changed: two event kinds
skills/agent-deck/references/ # changed: CLI reference for the new commands
```

**Structure decision**: the Task core lives in `internal/messaging` over `internal/statedb`, with delivery split out in `internal/intake` so each tool adapter is tested alone. The CLI files in `cmd/agent-deck` only parse flags and print. Phase 2 adds `internal/web/a2a` as a thin router over `internal/messaging` (FR-034).

## Complexity tracking

No constitution gate is violated, so nothing is listed.
