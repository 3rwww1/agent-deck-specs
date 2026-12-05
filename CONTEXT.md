# Session messaging

How one agent-deck session asks another for work and gets the result back. The names follow the A2A protocol (Agent2Agent, version 1.0.1, `specification/a2a.proto`), so the same words hold in agent-deck and on the A2A wire.

## Language

### What travels between sessions

**Message**:
One unit of communication from one session to another, carrying text and optionally pointing at a Task or a Context. A2A `Message`.
_Avoid_: send, ping, note

**Task**:
A unit of work one session owns for another, with an id, a Task state, and the Artifacts it produced. It remembers the Message that created it, which starts its history, and each later Message that names it joins that history. A2A `Task`.
_Avoid_: job, request, ticket

**Artifact**:
The result a Task produced, attached to that Task. It holds short text and data itself and points at files by link. A2A `Artifact`.
_Avoid_: reply, answer, response, output

**Context**:
The thread that groups related Tasks and Messages under one id. A2A `context_id`; A2A has no Context object of its own.
_Avoid_: thread, conversation, topic

**Task state**:
Where a Task is in its lifecycle, one of the A2A `TaskState` values: submitted, working, input required, auth required, completed, failed, canceled, rejected.
_Avoid_: status (A2A `TaskStatus` is the state plus an optional Message and a timestamp)

### Who is involved

**Client**:
Whoever sends a Message or asks for a Task: a Client session or a Script client. A2A `ROLE_USER`.
_Avoid_: sender, caller, parent (a parent is a launch relation, not a messaging role)

**Client session**:
A Client that is an agent-deck session driven by a model. It learns of Task changes by push.

**Script client**:
A Client that is a deterministic process, such as a script, a hook, CI, or a service. A service learns of Task changes through a Push target; a script with no listener gets or waits on the Task.
_Avoid_: bot, automation

**Push target**:
Where a Script client asks to be told when its Task changes, such as a command to run. A2A `TaskPushNotificationConfig`.
_Avoid_: callback, webhook (a webhook is one kind of Push target)

**Agent session**:
The session that receives a Message and owns the resulting Task. Only a session with an Agent Card can be one. A2A `ROLE_AGENT`.
_Avoid_: receiver, worker, child

**Agent Card**:
The description a session publishes to say it can take Messages. It is built from the Role of the Adopted Agent that owns the session; a session with no Adopted Agent describes itself by its title and tool. A session whose Role has a blank description publishes none. A session whose tool has no Native intake, such as a shell, publishes none, and neither does a pi session in phase 1. A2A `AgentCard`.
_Avoid_: agent card (the preview panel of an Adopted Agent)

**Adopted Agent**:
An assignment of an agent to a place, paired with the Role it plays there. It can own sessions; it is not itself an Agent session. Existing agent-deck term.
_Avoid_: agent (alone), post

**Role**:
The portable job description of an Adopted Agent, with a version. The source of an Agent Card's name, description and its one skill. Existing agent-deck term.
_Avoid_: persona, profile

**Assistant token**:
The named, revocable secret a Client presents on every call to agent-deck's web server, one per Client. Existing agent-deck term.
_Avoid_: API key, password

**Tailnet**:
The private network that joins a user's machines through Tailscale. The only network beyond the local machine that agent-deck serves on.
_Avoid_: VPN, LAN

**Native intake**:
A tool's own way to take a Message without anything being typed into its pane, such as a socket or a queue.
_Avoid_: paste, send-keys, injection

### Delivery evidence

**Receipt**:
The evidence a Client holds about how far one Message got, which only ever strengthens within one delivery attempt: durable, attempted, transport accepted, context observed, application acknowledged. Existing agent-deck term from the `comms` ledger, unrelated to Task state. This feature also keeps the latest attempt's Receipt in each Message's record in agent-deck's state database, whether or not the `comms` ledger is on.
_Avoid_: `ack`, delivery status

**Completion sentinel**:
The one line an Agent session prints at the end of its turn to report that its work finished, with ok or fail and a short summary, and optionally the Task it finishes. Existing agent-deck term.
_Avoid_: done marker, done line

### Expectations

**ETA**:
The time by which a Client expects a Task to reach a terminal Task state. Passing it flags the Task overdue, reminds a running Client session, and never changes the Task state.
_Avoid_: deadline, timeout, expiry

**agent-deck extension**:
The one A2A extension, named by its URI, that carries what A2A lacks: the hint that a Message expects a result, and the ETA (open: C15, phase 2 design).
_Avoid_: custom fields, metadata hack

### Where it runs

**Core daemon**:
The one background agent-deck process of a profile that keeps running when no window is open. The only process that sends ETA reminders and retries a failed push. Existing agent-deck term.
_Avoid_: notify daemon (a different process), service, background job
