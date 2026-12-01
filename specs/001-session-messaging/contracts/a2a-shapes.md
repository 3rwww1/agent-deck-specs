# Contract: A2A JSON shapes

Phase 1 prints these objects from the CLI; phase 2 serves the same objects from the A2A server. Field names follow the A2A 1.0.1 protocol buffer definition in its JSON form: lowerCamelCase names, enum values as their full names such as `TASK_STATE_COMPLETED` (FR-001). agent-deck adds nothing outside `metadata` and `extensions`.

## Task

```json
{
  "id": "01JF8Q4M3ZV7T6X2K9N5R1B0CD",
  "contextId": "01JF8Q4M3Y0000000000000000",
  "status": {
    "state": "TASK_STATE_INPUT_REQUIRED",
    "message": { "messageId": "01JF...", "role": "ROLE_AGENT", "parts": [{ "text": "Which branch?" }] },
    "timestamp": "2026-12-01T10:15:00Z"
  },
  "artifacts": [],
  "history": [],
  "metadata": {
    "agent-deck": {
      "agentSession": "a1b2c3d4-1789969623",
      "clientSession": "e5f6a7b8-1789960000",
      "eta": "2026-12-01T11:00:00Z",
      "overdue": false,
      "reason": "",
      "pushTargets": [
        { "id": "01JF...", "deliveries": [{ "id": "01JF...", "state": "TASK_STATE_INPUT_REQUIRED", "status": "pending", "attempts": 2 }] }
      ]
    }
  }
}
```

- **`history`** is filled only with `task get --history`. It starts with the creating Message, then lists every Message whose `taskId` is this Task, oldest first (FR-041, C24). Notifications never appear (C25).
- **`metadata.agent-deck`** carries the agent-deck state that A2A has no field for. `reason` holds the Task's `state_reason` from every source: the `task fail --reason` text, the sentinel's `summary=` text and the failures agent-deck causes (FR-008, FR-016). It is empty when the state has no reason.
- **`status.message`** is set only for `input_required`, from the question Message of `task input-required --message`. No reason text reaches it.

## Message

```json
{
  "messageId": "01JF...",
  "contextId": "01JF...",
  "taskId": "01JF...",
  "role": "ROLE_USER",
  "parts": [{ "text": "Rebase on main and rerun the tests." }],
  "metadata": {
    "agent-deck": {
      "fromSession": "e5f6a7b8-1789960000",
      "expectsResult": true,
      "eta": "2026-12-01T11:00:00Z"
    }
  }
}
```

- **`taskId`** is present only on a Message that names a Task (FR-043). The creating Message has none.
- **The agent-deck extension lives in `metadata.agent-deck`** in phase 1. Start-if-stopped is a CLI flag only; how A2A carries it waits on C15. Phase 2 also declares it as an A2A extension on the Agent Card, under a URI the phase 2 design picks.
- **The role comes from `messages.role`:** `ROLE_AGENT` for the question of `task input-required`, `ROLE_USER` for every other Message.

## Artifact

```json
{
  "artifactId": "01JF...",
  "name": "test-report",
  "parts": [
    { "text": "12 passed, 0 failed" },
    { "url": "file:///home/me/project/report.html", "mediaType": "text/html" }
  ]
}
```

- **Text and data parts are inline, 64 KB per Task in total.** A file is a `url` part with a `file://` or `https` scheme, never a `raw` part (FR-019).

## Agent Card

```json
{
  "name": "reviewer",
  "description": "Reviews Go pull requests against the repo rules.",
  "version": "1",
  "capabilities": { "streaming": false, "pushNotifications": false },
  "defaultInputModes": ["text/plain"],
  "defaultOutputModes": ["text/plain"],
  "skills": [
    {
      "id": "reviewer",
      "name": "reviewer",
      "description": "Reviews Go pull requests against the repo rules.",
      "tags": ["agent-deck"]
    }
  ]
}
```

- **With a Role:** `name` and the skill `id` and `name` come from the Role name; both descriptions come from `spec.description` (FR-031).
- **Without an Adopted Agent:** `name` and the skill `name` are the session title, the skill `id` is the session id, and both descriptions are `<title> (<tool>)`.
- **Phase 2 adds `supportedInterfaces`, `securitySchemes` and `securityRequirements` and sets `capabilities`**, while the name, descriptions and skill stay identical (FR-033, FR-034, FR-035).
- **`version`** is the Role's `metadata.version` when there is a Role, and `1` otherwise.
- **`capabilities` stay false in phase 1**, because no A2A endpoint serves streaming or push configs yet. Phase 2 sets them to what the server offers.

## Task state names

| agent-deck state | A2A enum |
|---|---|
| `submitted` | `TASK_STATE_SUBMITTED` |
| `working` | `TASK_STATE_WORKING` |
| `input_required` | `TASK_STATE_INPUT_REQUIRED` |
| `auth_required` | `TASK_STATE_AUTH_REQUIRED` |
| `completed` | `TASK_STATE_COMPLETED` |
| `failed` | `TASK_STATE_FAILED` |
| `canceled` | `TASK_STATE_CANCELED` |
| `rejected` | `TASK_STATE_REJECTED` |
