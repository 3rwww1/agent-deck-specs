# Contract: CLI commands

Phase 1 commands. Names follow Q22 and R13 in [`research.md`](../research.md). Every command takes `--profile` like the existing commands and resolves the profile before it reads or writes anything. With `--json`, a success prints one JSON object and an error prints `{"success": false, "error": "<text>", "code": "<CODE>"}` through the existing `CLIOutput`, and the command exits non-zero. Task and Message objects use the A2A JSON shapes in [`a2a-shapes.md`](a2a-shapes.md).

## `agent-deck message send`

```text
agent-deck message send <session> [<text> | --message-file <path>]
    [--expect-result] [--task <id>] [--context <id>]
    [--eta <time>] [--push-cmd <argv-json>]
    [--start-if-stopped] [--json]
```

| Flag | Meaning | Requirement |
|---|---|---|
| `--expect-result` | sets the "expects a result" hint, so the Message creates a Task | FR-010 |
| `--task <id>` | names an existing Task: the Message is a reply to it | FR-043 |
| `--context <id>` | joins an issued Context | FR-018 |
| `--eta <time>` | RFC 3339 time or a duration such as `30m` | FR-025 |
| `--push-cmd <argv-json>` | registers one Push target command, as a JSON array | FR-021 |
| `--start-if-stopped` | starts a stopped Agent session, then delivers | FR-008 |

- **Checks run in this order**, and the first failure stops the command with nothing recorded:
  1. Text present and at most 64 KB in UTF-8: `MESSAGE_TOO_LARGE`, else `INVALID_INPUT`.
  2. `--task` with `--eta` or `--push-cmd`: `INVALID_INPUT` (FR-043, C20, C26).
  3. `--eta` or `--push-cmd` without `--task` and without `--expect-result`: `INVALID_INPUT` naming `--expect-result` (FR-044).
  4. Target resolves to one session, publishes an Agent Card and is not a shell or a pi session: `NOT_FOUND`, `AMBIGUOUS`, `NOT_AN_AGENT_SESSION` (FR-005, FR-042). Every Agent Card build error also fails with `NOT_AN_AGENT_SESSION` and the builder's text: a blank `spec.description` names the Role file and `spec.description` (C22), a definition that does not load names its file, and a `spec.role` that is not loaded names the Role (R11).
  5. Named Task exists, is not terminal and has the target as its Agent session; named Context was issued and matches the Task: `NOT_FOUND`, `TASK_TERMINAL`, `CONTEXT_UNKNOWN`, `INVALID_INPUT` (FR-018, FR-043).
  6. `--eta` or `--push-cmd` set and no running Core daemon: `CORE_DAEMON_REQUIRED`, naming `agent-deck daemon serve` (FR-027).
  7. Target stopped and no `--start-if-stopped`: `SESSION_STOPPED`, text `session stopped` (FR-009).
- **Then the command records, starts and delivers:** it writes the Message record, any new Task and its `--push-cmd` Push target in one transaction, through `StateDB.InsertMessageWithTask` (R1), starts the target if asked (60 seconds, FR-008), and delivers through the Native intake.
- **A failed start or delivery prints `INTAKE_FAILED`** through `CLIOutput.ErrorWithData`, with the `message`, any `task` and the `receipt`, so the caller learns the Task id.
  - A Task this Message created moves to `failed`, with the reason `agent session did not start` or `delivery failed: <receipt detail>`. The move applies only on the `state_seq` the insert wrote, 0, so a Task the Agent session already reported on, after a write that reached it before the Receipt failed, keeps the state it reported. Otherwise it never stays open, and the command delivers that move's notifications and Push targets at once, as every `task` subcommand does.
  - A reply moves its Task from `input_required` to `working` only after the intake accepts it, so a failed reply leaves the Task in `input_required`. The reply still joins the Task's history, with its `failed` Receipt (FR-041).
  - The move applies only on the `state_seq` that check 5 read. A Task that changed after the check, ended, answered by another reply or moved to a new question, keeps its state, and the reply still succeeds with `task` in its current state: the reply answered the question the check saw, never a later one.
- **With the `comms` ledger on, the command writes one send record and one delivery record, both keyed by the Message id, through `intake`** (FR-041).
  - An accepted Native intake hand-off records the delivery state `typed`, the same state `session send` records for a hand-off whose landing it has not seen.
  - A failed start or delivery records `failed`, with the Receipt detail.
- **The sender is a Client session only in its own profile.** `AGENTDECK_INSTANCE_ID` counts only when `AGENTDECK_PROFILE` equals the resolved profile; otherwise the sender is a Script client (FR-002).
- **Success output:**

  ```json
  {
    "success": true,
    "message": { "messageId": "01JF...", "contextId": "01JF...", "role": "ROLE_USER", "parts": [{ "text": "..." }] },
    "task": { "id": "01JF...", "contextId": "01JF...", "status": { "state": "TASK_STATE_SUBMITTED" } },
    "receipt": { "state": "transport_accepted" }
  }
  ```

  - `task` is absent for a plain Message, and holds the named Task in its current state for a reply (C21).
  - `message` is the Message this command stored, the sender's own request or reply. Phase 1 never prints the Agent's answer here: the caller reads it through `task get` or `task wait`.
  - `receipt` is separate from `task` (C21).

## `agent-deck task`

| Subcommand | Effect | Requirement |
|---|---|---|
| `task get <id> [--history] [--json]` | prints the Task, with `overdue` and each Push target's delivery `status` | FR-023, FR-024, FR-025 |
| `task wait <id> [--until <state>,...] [--timeout <d>] [--json]` | blocks until the Task reaches a listed state, by default any terminal or interrupted one, and fails at once on a terminal state outside the list | FR-023 |
| `task working <id>` | moves the Task to `working` | FR-011 |
| `task input-required <id> [--message <text>]` | moves it to `input_required`; the text joins the history as the Agent's question | FR-011 |
| `task complete <id> [--artifact-file <path>] [--artifact-link <url>] [--artifact-text <text>]` | moves it to `completed`, with optional Artifacts; each Artifact flag repeats | FR-011, FR-019 |
| `task fail <id> [--reason <text>]` | moves it to `failed`, with the reason stored as `state_reason` | FR-011 |
| `task cancel <id>` | moves it to `canceled` and sends the Agent session a Message | FR-014 |
| `task push add <id> --cmd <argv-json>` | registers a Push target on an open Task, fired from the next state change on; needs a running Core daemon | FR-021, FR-027 |

- **Artifact flags repeat, and each occurrence adds one Artifact with one Part** (FR-019):
  - `--artifact-file <path>`: a file part whose `url` is `file://` and the absolute path, named after the file's base name. A relative path resolves against the working directory, and a path that is not a regular file fails with `INVALID_INPUT`. The file is never read or copied, so it counts nothing toward the cap.
  - `--artifact-link <url>`: a file part with that `url`, named after the URL's last path segment, or its host when the path is empty. A scheme other than `https` fails with `INVALID_INPUT`.
  - `--artifact-text <text>`: an inline text part with no name, counted toward the 64 KB Task-wide cap.
  - No phase 1 flag makes a data part. The cap and `inline_bytes` count data parts all the same, so the phase 2 A2A server, which accepts them, needs no store change.
  - A set that exceeds the cap fails with `ARTIFACTS_TOO_LARGE` and the hint to write a file and link it, and the Task keeps its state.
- **No caller check** (FR-011). Any session or script may run every subcommand.
- **A move out of a terminal state fails with `TASK_TERMINAL`** and changes nothing (FR-013).
- **A move that loses the compare-and-set on every retry fails with `TASK_CONTENDED`** and changes nothing, so the caller can run it again.
- **`task working` on a `working` Task succeeds and changes nothing.** Any other move the `data-model.md` state diagram lacks fails with `INVALID_INPUT` and changes nothing.
- **A notification is a plain Message whose text points at `task get`** (FR-014, FR-020). Each one carries `aboutTask` with the Task id in the agent-deck extension.
  - On a cancel, the Agent session gets `agent-deck: task <id> was canceled, stop working on it (agent-deck task get <id>)`.
  - On a terminal or interrupted state, the Client session gets `agent-deck: task <id> is now <state> (agent-deck task get <id>)`. `<state>` is the stored name, such as `input_required`, and a `state_reason` follows it after a colon.
  - A session that is both Client and Agent of a canceled Task gets only the Agent text.
- **`task wait` exit codes:** 0 when a listed state is reached, non-zero on `--timeout`. A terminal state outside `--until` ends the wait at once, non-zero, with `TASK_TERMINAL` and the Task, so `--until working` on a Task that fails never waits forever.
- **`task push add` on a terminal Task fails with `TASK_TERMINAL`** and records nothing. On an open Task the target fires from the next state change on: the state the Task is already in sends it nothing.

## `agent-deck session card` and `session cards`

```text
agent-deck session card <session> --json
agent-deck session cards --json
```

- **`session card`** prints one Agent Card. A session with no Native intake fails with `NOT_AN_AGENT_SESSION`. Every other build error fails with `NOT_AN_AGENT_SESSION` too, with the builder's text, such as the one naming `spec.description` for a blank description (FR-031, FR-032).
- **`session cards`** prints `{"cards": [{"sessionId": "...", "card": {...}}]}` for every session that publishes a card and leaves out the rest, so one bad Role never fails the list (C23).

## Completion sentinel

```text
===AGENTDECK_DONE=== status=<ok|fail> task=<id> summary=<text>
```

- **`task=` is optional and must come before `summary=`**, which runs to the end of the line (R10). Only the text before `summary=` is read for `task=`, so a summary that contains `task=` names no Task.
- **`status=ok` moves the Task to `completed`, `status=fail` to `failed`** (FR-012). A sentinel without `task=` behaves as today.

## Error codes

- **New:** `MESSAGE_TOO_LARGE`, `ARTIFACTS_TOO_LARGE`, `NOT_AN_AGENT_SESSION`, `SESSION_STOPPED`, `CORE_DAEMON_REQUIRED`, `TASK_TERMINAL`, `TASK_CONTENDED`, `CONTEXT_UNKNOWN`, `INTAKE_FAILED`.
- **Reused:** `INVALID_INPUT` (already in `internal/core/errors.go`), `NOT_FOUND` and `AMBIGUOUS`, with their current meaning.
- **`DELIVERY_FAILED` is not used.** `session send` returns it for its own failures, a failed Claude socket write included, with no Task id. `INTAKE_FAILED` carries the `message`, any `task` and the `receipt`, so a caller learns the Task id it must follow and never mistakes a failed Message for a failed `session send`.
