# Data model: Session-to-session messaging

Phase 1 of the plan. Every table lives in the per-profile `state.db` (R1 in [`research.md`](research.md)). Every id is a ULID (R2). Timestamps are Unix milliseconds in `INTEGER` columns, like the existing tables. Nothing here is ever deleted (FR-030, FR-041).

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

    contexts {
        text id PK
        integer created_at
    }
    messages {
        text id PK
        text kind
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
        text task_state
        text status
        integer attempts
        integer first_attempt_at
        integer next_attempt_at
        text last_error
    }
    task_notifications {
        text task_id FK
        text recipient_session
        text task_state
        text status
        integer created_at
    }
```

## Tables

### `contexts`

- **One row per Context id agent-deck issued** (FR-018). A Message without a Context inserts a row; a Message naming an id not in this table is refused with `CONTEXT_UNKNOWN`.

### `messages`

- **One row per Message, plain sends included** (FR-041).
- **`kind`** is `message` for a Message a session sent, or `notification` for a Message agent-deck sent about a Task (FR-020). A notification row never has `task_id` set, so it never joins a Task's history (C25); the Task it is about is in `ext_json`.
- **`from_session`** is the sender's `AGENTDECK_INSTANCE_ID`, or empty for a Script client (R5). For a notification it is empty.
- **`task_id`** is set only when the sender named a Task (FR-043). The Message that creates a Task keeps `task_id` empty; the link runs the other way, through `tasks.created_by_message_id` (C16, C24).
- **`ext_json`** holds the agent-deck extension: `expectsResult`, `eta`, `startIfStopped`, and for a notification `aboutTask`.
- **`receipt`** holds the latest delivery attempt's Receipt state, using the existing `comms` names (`durable`, `attempted`, `transport_accepted`, `failed`, `unknown`). `receipt_detail` holds the reason on `failed`.
- **Indexes**: `(task_id, id)` for history, `(to_session, id)` and `(from_session, id)` for per-session reads.

### `tasks`

- **One row per Task** (FR-029). `state` uses the A2A names in snake case: `submitted`, `working`, `input_required`, `completed`, `failed`, `canceled`, `rejected`, `auth_required`.
- **`state_reason`** holds the reason of a failure that agent-deck caused: `agent session deleted` (FR-016), `agent session did not start` (FR-008).
- **`created_by_message_id`** is set once, on insert, and never updated (C24).
- **`agent_session`** is the target of the creating Message; **`client_session`** is its `from_session`, empty for a Script client.
- **`eta`** is optional. `eta_notified_at` is set when the Core daemon sends the ETA Message, so it is sent once (FR-025).
- **Indexes**: `(agent_session, state)` for the restart list, `(client_session)`, and `(eta)` where `eta_notified_at IS NULL` for the Core daemon scan.

### `task_artifacts`

- **One row per Artifact.** `parts_json` holds A2A `Part` objects; a file part holds only a `url` with a `file://` or `https` scheme (FR-019).
- **`inline_bytes`** is the UTF-8 size of the text and data parts. An insert that makes the Task's sum pass 64 KB is refused (FR-019).

### `push_targets`

- **One row per Push target command a Script client registered** (FR-021). `argv_json` is a JSON array of strings, run with no shell (R9).

### `push_deliveries`

- **One row per Push target per terminal or interrupted state**, so its `id` is the delivery id reused on every retry (FR-022).
- **`status`**: `pending`, `delivered` or `abandoned`. `next_attempt_at` follows the R9 schedule; `abandoned` is set 24 hours after `first_attempt_at` (FR-024).

### `task_notifications`

- **One row per notification held for a stopped Client session** (FR-039). The key is `(task_id, recipient_session, task_state)`, so a repeated write is a no-op under `withBusyRetry`.
- **`status`**: `pending` until the catch-up list is delivered, then `delivered`. A `working` state never gets a row.

## Task states

```mermaid
stateDiagram-v2
    [*] --> submitted: message send --expect-result
    submitted --> working: task working / reply
    submitted --> input_required: task input-required
    working --> input_required: task input-required
    input_required --> working: reply naming the Task (FR-015)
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

- **Terminal states are final** (FR-013). A move out of `completed`, `failed`, `canceled` or `rejected` is refused with `TASK_TERMINAL`, and a second terminal report changes nothing.
- **A reply to `submitted` or `working` changes no state** (FR-043). Only a reply to `input_required` moves the Task, back to `working`.
- **No timer moves a state** (FR-017). Overdue is computed on read: `eta` is set, `eta` is in the past, and the state is not terminal.
- **`rejected` and `auth_required` exist for A2A** but no phase 1 command reaches them. "Interrupted" means `input_required` or `auth_required`.

### What each change triggers

| Change | Client session running | Client session stopped | Script client |
|---|---|---|---|
| to `working` | nothing | nothing | nothing |
| to an interrupted state | push Message | `task_notifications` row | Push target runs |
| to a terminal state | push Message | `task_notifications` row | Push target runs |
| to `canceled` | as terminal, plus a Message to the Agent session (FR-014) | same | same |

## Validation rules

- **Text over 64 KB UTF-8 is refused** with `MESSAGE_TOO_LARGE` and the hint to send a file path (FR-007).
- **A Message naming a Task and setting an ETA or a Push target is refused** before any other check that touches state (FR-043, C20, C26).
- **A Message naming no Task and setting an ETA or a Push target without the expects-result flag is refused** with an error naming `--expect-result` (FR-044).
- **A Context id that differs from the named Task's Context is refused** (FR-043).
- **A target with no Native intake, a shell, a pi session or a Role with a blank `spec.description` is refused** before any Task is created (FR-005, FR-042).
