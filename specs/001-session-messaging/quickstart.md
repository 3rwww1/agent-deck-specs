# Quickstart: Validate session-to-session messaging

Runnable checks that prove phase 1 works end to end. Each one maps to a user story or a success criterion in [`spec.md`](spec.md). Commands and output shapes are in [`contracts/cli.md`](contracts/cli.md); stored state is in [`data-model.md`](data-model.md).

## Prerequisites

- **Run everything inside a container**, never on a host, as the upstream `AGENTS.md` requires. Use `make verify-docker` for the Go suites and a throwaway container for the manual checks below.
- **The container image has `tmux` and fake tool binaries** that implement each Native intake (R15 in [`research.md`](research.md)): a Claude socket server, an `opencode api` stub and a `codex queue` stub. Each stub records what it received in a file the check reads.
- **A test profile**, `AGENTDECK_PROFILE=_test`, with two sessions: `agent` on a fake `claude` and `client` on a fake `opencode` 2 or later, the version `SupportsOpenCodeQueue` checks.
- **A file `report.txt` in the working directory**, which check 2 links as an Artifact.

## Automated suites

```bash
make verify-docker VERIFY_ARGS="--stages test --pkgs './internal/statedb/... ./internal/intake/... ./internal/messaging/... ./cmd/agent-deck/...'"
```

- **Expected:** every package passes.
- **The revert-check is a separate run:** `FULL_TESTS=1 skills/agent-deck/scripts/contributing/self-check.sh pr-body.md` inside a container. `verify-docker` does not run it.
- **`--pkgs` takes one value**, so the package list is quoted as one argument.

## Manual checks

### 1. A plain Message reaches the Agent session through its Native intake (SC-001)

```bash
agent-deck message send agent "hello" --json
```

- **Expected:** `receipt.state` is `transport_accepted`, no `task` field, and the fake Claude socket log holds `hello`. The pane's input line is empty: nothing was typed.

### 2. A Task runs to completion and the Client gets one push (story 1, SC-002)

```bash
id=$(AGENTDECK_INSTANCE_ID=<client-id> agent-deck message send agent "run tests" --expect-result --json | jq -r .task.id)
agent-deck task working "$id"
agent-deck task complete "$id" --artifact-file report.txt
agent-deck task get "$id" --history --json
```

- **Expected:** the Task ends in `TASK_STATE_COMPLETED` with one Artifact. The `opencode api` stub log holds exactly one notification for `completed` and none for `working`. `history` starts with the `run tests` Message.

### 3. A stopped Client session gets one catch-up list (story 5, FR-039)

1. Stop `client`, create a Task from it as in check 2, then move the Task to `working`, then to `input_required`.
2. Start `client`.

- **Expected:** one listing Message naming the Task as `input_required`. No session started while it was stopped.

### 4. A reply resumes a Task in input required (story 2, FR-015, FR-043)

Check 2 completed its Task, so this check starts a new one.

```bash
id=$(AGENTDECK_INSTANCE_ID=<client-id> agent-deck message send agent "fix the build" --expect-result --json | jq -r .task.id)
agent-deck task input-required "$id" --message "which branch?"
agent-deck message send agent "main" --task "$id" --json
```

- **Expected:** the reply returns the same Task as `TASK_STATE_WORKING`, with a separate `receipt`.

### 5. Refusals come first and record nothing (FR-005, FR-043, FR-044)

The rows that name `--task` need an open Task, so the check creates one first.

```bash
id=$(AGENTDECK_INSTANCE_ID=<client-id> agent-deck message send agent "check refusals" --expect-result --json | jq -r .task.id)
```

| Command | Expected `code` |
|---|---|
| `message send <shell-session> "x"` | `NOT_AN_AGENT_SESSION` |
| `message send agent "x" --eta 30m` | `INVALID_INPUT`, naming `--expect-result` |
| `message send agent "x" --task "$id" --eta 30m` | `INVALID_INPUT`, with or without a Core daemon |
| `message send agent "x" --expect-result --eta 30m`, no Core daemon | `CORE_DAEMON_REQUIRED` |
| a stopped `agent`, no `--start-if-stopped` | `SESSION_STOPPED` |
| `message send <pi-session> "x"` | `NOT_AN_AGENT_SESSION` |
| `message send <blank-role-session> "x"` | `NOT_AN_AGENT_SESSION`, naming `spec.description` |
| `message send <prefix-matching-two> "x"` | `AMBIGUOUS` |
| `message send client "main" --task "$id"` | `INVALID_INPUT`: `client` is not the Task's Agent session |

- **Expected:** the row count of `messages` and `tasks` in `state.db` is unchanged after each command.

### 6. Start if stopped, then deliver (story 5, SC-004)

```bash
agent-deck session stop agent
agent-deck events follow --session <agent-id> --kind session.started_by_message &
agent-deck message send agent "wake up" --start-if-stopped --json
```

- **Expected:** delivery within 60 seconds, one `session.started_by_message` event naming the sender, and no new history table.

### 7. A Push target retries with one delivery id (story 3, FR-022, FR-024, SC-003)

1. Run `agent-deck daemon serve` in the background.
2. Create a Task with `--expect-result --push-cmd '["/fake/push","fail-twice"]'` from a script, then complete it.

- **Expected:** the fake push command records three runs with the same `AGENTDECK_DELIVERY_ID`, 30 seconds and 1 minute apart, and `task get` shows the delivery as `delivered`.

### 8. Agent Cards (story 4, FR-031, FR-032)

```bash
agent-deck session card agent --json
agent-deck session cards --json
```

- **Expected:** one card with one skill. A session whose Role has a blank `spec.description` is missing from `cards`, and `card` on it fails with an error naming `spec.description`.
