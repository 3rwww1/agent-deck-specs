# Research: Session-to-session messaging

Phase 0 of the plan. Each entry settles one technical unknown the spec leaves to the plan. Decisions about behavior stay in [`decisions.md`](../../decisions.md); this file only picks how to build them in the agent-deck code base. Paths are relative to the agent-deck repository root.

## R1. Where Messages, Tasks and their parts are stored

- **Decision**: new tables in the per-profile `state.db`, opened through `internal/statedb`. Each table gets a `const xxxSchema = "CREATE TABLE IF NOT EXISTS ..."` and a `migrateXxx(e execer)` function in its own file, called from `Migrate()`. The tables are `contexts`, `messages`, `tasks`, `task_artifacts`, `push_targets`, `push_deliveries` and `task_notifications` (see [`data-model.md`](data-model.md)).
- **Rationale**: Q10 and C9 put Tasks and Message records in the state database. This is how the most recent tables were added (`watcher_delivery_refusals.go`), with no bump of `SchemaVersion`. The driver is the pure Go `modernc.org/sqlite` with WAL and a 5 second busy timeout, so a CLI command, the Core daemon and the TUI can write the same file. Every state change runs in one `Begin`/`Commit` transaction, and writes go through `withBusyRetry`, so each write must be idempotent.
- **Alternatives considered**:
  - The `comms` ledger, an append-only log under `<data>/comms/<profile>/`. Rejected: it is optional (`[comms] ledger = true`), and C9 needs a record whether or not it is on.
  - One JSON blob per Task. Rejected: the history query (C24) and the catch-up lists (C13) need joins on Task id and recipient.

## R2. Id format

- **Decision**: every new id is a ULID from `comms.NewID(time.Now())`, with no prefix. Message ids, Task ids, Context ids, Push target ids and delivery ids all use it.
- **Rationale**: the ULID helper already exists and is used for request ids. A ULID sorts by creation time across milliseconds, but randomly within one millisecond across processes, so history orders by `(created_at, id)`. A2A ids are opaque strings, so no prefix is required. The `t_03` in Q6 is an example, not a format.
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
| `claude` and Claude-compatible custom tools | `send.ResolveClaudeSocketTarget` plus one socket write (`internal/send/claudesocket.go`) | none: the socket never replies, so success means the bytes were written | `transport_accepted` |
| `opencode2`, gated by `SupportsOpenCodeQueue` | `Instance.QueueOpenCodePrompt` (`internal/session/opencode_queue.go`) | the reply's `data.id` starts with `msg_`, the `sessionID` matches and `delivery == "queue"` | `transport_accepted` |
| `codex` and Codex-compatible custom tools | new: `codex queue --thread <CodexSessionID> --message <text>` | exit code 0 | `transport_accepted` |

- **Decision**: `agent-deck message send` calls the adapter directly and never goes through `chooseSendTransport` or `performSend`. An `*send.Unavailable` or a `*send.CommittedError` becomes a `failed` Receipt, never a tmux fallback (Q8). Every tool not in the table, a shell session, and `pi` (C8) get no adapter, so the target publishes no Agent Card and the Message is refused.
- **Rationale**: `performSend` falls back to tmux on `*send.Unavailable`, which is exactly what Q8 forbids, so the new path must not share that function. It does share the per-target send lock (`session.AcquireSendLock`), so a Message and a `session send` to the same pane never interleave.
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
- **Stopped or refusing Client session**: when the Client session is stopped, or its intake refuses the push, the push is written as a pending row in `task_notifications`, and nothing starts the session (C2). The next start's catch-up list carries it. A deleted Client session gets no row.
- **Rationale**: `AGENTDECK_INSTANCE_ID` is the variable agent-deck already sets in every session it runs. A notification row per recipient lets the catch-up list (C13) select only terminal and interrupted states, with no need to replay the Task's history.
- **Alternatives considered**: the existing inbox (`<agent-deck-dir>/inboxes/<parent-id>.jsonl`). Rejected: it is keyed by launch parent, not by Client, and its wake path types into the pane (`sendWakeNudgeTyped`).

## R6. Lists sent on start and restart

- **Decision**: one helper, `messaging.DeliverStartLists(inst)`, runs after a session starts or restarts. It sends at most two Messages:
  - for an Agent session with open Tasks, one Message listing them (FR-016). A Task whose creating Message has no `transport_accepted` Receipt yet is left out: the Agent has not seen it, and `--start-if-stopped` delivers it right after the start;
  - for a Client session with pending `task_notifications`, one Message listing them, after which the rows are marked delivered (FR-039).
- **Where it runs**: `Instance.Start`, `StartWithMessage` and `restartRecorded` call a new hook variable, `session.PostStartHook`, where `recoverConductorAfterSpawn` already runs. `internal/messaging` sets the hook at init, the pattern of `StopAfterKillHook`, so `session` never imports `messaging` and the `session -> messaging -> intake -> session` cycle never forms.
- **The hook never blocks the start.** It runs one indexed query; with a list due, it starts one goroutine and returns. The goroutine waits for the intake (R4), then takes the send lock. A caller that holds the send lock during a restart (`session restart --if-idle`, core `IfIdle`) releases it when the restart returns, so the goroutine waits instead of deadlocking.
- **Every list goroutine is joined (review rule 4).** They are tracked by one `sync.WaitGroup`: a CLI command that starts a session waits on it before it exits, and the TUI, web server and Core daemon wait on it at shutdown.
- **Rationale**: every start path (CLI, TUI, web, `core.sessionStart`, the registry restart) ends in those three methods. Placing the hook there follows review rule 1 (fix the siblings) by construction. The startup hot path gains one indexed query, timed before and after as upstream `AGENTS.md` asks.
- **Alternatives considered**: delivering the lists from the Core daemon. Rejected: Q20 says a Task with neither an ETA nor a Push target works without the Core daemon, and the lists belong to those Tasks too.

## R7. Session deletion

- **Decision**: `session.SweepRemovedSession` gains a `profile` argument and runs the new cleanup: every open Task whose Agent session is `id` moves to `failed` with the reason `agent session deleted`, and the pending `task_notifications` rows whose recipient is `id` are dropped.
- **Rationale**: every final delete reaches `SweepRemovedSession`. Immediate deletes (CLI, worktree finish, conductor teardown) call it through `CleanupRemovedSession(profile, id)`. Deletes that can be undone (TUI, web) reach it once final, through `Storage.FinalizeRemovedSessions` and `Storage.ReconcileRemovedSessionSweeps`, which pass the profile `Storage` already holds. An undone delete therefore keeps its Tasks open.

## R8. Core daemon jobs

- **Decision**: `daemonServe` (`cmd/agent-deck/daemon_cmd.go`) starts one new goroutine, `messaging.RunJobs(ctx, db)`, after it acquires `daemon.lock`. Every 5 seconds it sends due ETA Messages and reruns due push deliveries. It also runs once right at start, which is the catch-up of Q20.
- **`daemonServe` owns the job context and joins it (review rule 4).** `srv.Serve` builds its own context, and a `daemon stop` request ends it without cancelling the signal context. So `daemonServe` derives a job context with its own cancel func, and once `srv.Serve` returns for any reason, it cancels that context and waits on a `sync.WaitGroup` before it exits.
- **Daemon check**: `agent-deck message send` and `task push add` call `daemon.Probe(paths)` and accept only `running`. `stale`, `unknown` and `absent` all refuse with the error that names `agent-deck daemon serve` (Q20).
- **Rationale**: `daemon serve` has no periodic job today. The recurring jobs in `notify-daemon` are per-host, not per-profile, and Q19 ties the jobs to the owner lock `daemon.lock`.
- **Alternatives considered**: a throttled `maybeX()` inside `TransitionDaemon.SyncOnce`. Rejected: Q19 names the Core daemon, and `notify-daemon` holds no per-profile owner lock.

## R9. Push target commands

- **Decision**: a phase 1 Push target is an argument list, run with no shell. The command gets the facts as environment variables built through `internal/childenv`: `AGENTDECK_TASK_ID`, `AGENTDECK_TASK_STATE` (the A2A enum name, such as `TASK_STATE_COMPLETED`) and `AGENTDECK_DELIVERY_ID`. It also gets the Task as A2A JSON on standard input. Exit code 0 means delivered; anything else, or no exit within 30 seconds, is a failed attempt.
- **Retry schedule** (Q21): 30 s, 1 min, 2 min, 4 min, 8 min, then every 10 min, until 24 hours after the first attempt, then `abandoned`. The schedule is a pure function of the attempt number and the first attempt time, so a restarted Core daemon recomputes it from the stored row.
- **First attempt**: runs in the command that changed the Task state (Q19), after the transaction commits.
- **Rationale**: no shell means no quoting bugs and no injection from Task text. `childenv` is required by the `forbidigo` lint rule.

## R10. Completion sentinel with a Task id

- **Decision**: `ParseDoneSentinel` reads an optional `task=<id>` field. Because `summary=` runs to the end of the line, `task=` must come before `summary=`: `===AGENTDECK_DONE=== status=ok task=<id> summary=<text>`. `detectDoneSentinel` in the Stop hook and the Codex hook path apply the reported terminal state to the Task through the same function the `task` command uses, so the first terminal report wins (Q4). `status=ok` maps to `completed` and `status=fail` to `failed`.
- **Late transcript write**: Claude may fire the Stop hook before it writes the last turn, and `detectDoneSentinel` then returns pending. The hook re-reads the transcript tail every 250 ms for up to 5 seconds. If the scan is still pending, it records the transcript path as today, and one shared function applies the `task=` field on the next scan; both `notify-daemon` and the Core daemon job loop call it.
- **Rationale**: the hooks run in the reporting session's own process, so in the common case the Task changes with no daemon running. The bounded re-read covers most late flushes; the shared later scan covers the rest whenever either daemon runs.
- **Alternatives considered**: applying it in `transition_daemon_turns.go`. Rejected: that path runs only when `notify-daemon` runs.

## R11. Agent Card build

- **Decision**: a new function, `cards.Build(inst, posts)`, finds the `agents.Post` whose `spec.runtime.adoptedSessionId` equals the session id (`agents.LoadAll`), then loads its `agents.Role`.
  - With a Role: name from `role.metadata.name`, description and the one skill from `role.spec.description`. A blank description returns the error that names `spec.description` (C14).
  - With no Post: name from the session title, description and skill from the title and tool (C5).
  - A Post with no Role: the same title card as no Post (C5).
  - A Definition with a `LoadError`: an error naming the file; `session cards` leaves the session out (C23).
  - No adapter in R3: no card.
- **Card shape**: the phase 1 fields of A2A `AgentCard` in proto3 JSON (`name`, `description`, `version`, `capabilities`, `defaultInputModes`, `defaultOutputModes`, `skills`), see [`contracts/a2a-shapes.md`](contracts/a2a-shapes.md). Phase 2 adds `supportedInterfaces`, `securitySchemes` and `securityRequirements` and sets `capabilities`; the name, descriptions and skill never change (Q14).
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

- **Decision**: a new component constant, `CompMessaging = "messaging"`, in `internal/logging/logger.go`. Event names are snake_case: `push_attempt_failed`, `push_abandoned`, `eta_message_sent`, `intake_not_ready`.

## R15. Tests

- **Decision**: every Go test runs in a container, through `make verify-docker` or `self-check.sh` with `FULL_TESTS=1`, never on a host. Storage tests use the `newTestDB(t)` helper. End-to-end tests start real tmux sessions in the container, with fake tool binaries that implement each Native intake (a Claude socket server, an `opencode api` stub, a `codex queue` stub), so no test runs a real model CLI.
- **Rationale**: upstream `AGENTS.md` bans `go test` on a host and running real agent CLIs against a real config.

## R16. Phase 2 spikes

These stay open until phase 2 design and do not block phase 1:

- **A2A conformance kit with a path base address** (Q17): run `a2aproject/a2a-tck` with `--sut-host http://127.0.0.1:<port>/a2a/<session-id>/`. If it fails, CI gives the test session its own port.
- **gRPC on the `agent-deck web` port without TLS** (Q16): check that the current `net/http` server can serve HTTP/2 cleartext next to HTTP/1.1, or whether the listener needs a connection multiplexer.
- **C11, C15 and C19** stay open in `decisions.md`.
