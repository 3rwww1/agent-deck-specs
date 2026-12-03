# Feature specification: Session-to-session messaging

**Feature branch**: `001-session-messaging`

**Created**: 2026-11-30

**Status**: Draft

**Input**: User description: "Session-to-session messaging for agent-deck, phase 1 (native Task core with per-tool adapters) and phase 2 (full A2A 1.0.1 server). Every design decision is settled in decisions.md (Q1-Q27) and every term is defined in CONTEXT.md; the spec must follow both verbatim and invent nothing beyond them. Later topics in decisions.md are out of scope."

Terms in capitals (Message, Task, Artifact, Context, Task state, Client, Client session, Script client, Push target, Agent session, Agent Card, Adopted Agent, Role, Assistant token, Tailnet, Native intake, Receipt, Completion sentinel, ETA, agent-deck extension, Core daemon) are defined in [`CONTEXT.md`](../../CONTEXT.md). Each requirement cites the decision in [`decisions.md`](../../decisions.md) it comes from.

## Clarifications

### Session 2026-11-30

- Q: Who may change a Task's state? → A: Any session may change any Task. agent-deck checks neither which session moves a Task to working, input required, completed or failed, nor which session cancels it (C1).
- Q: What happens to a push when its Client session is stopped? → A: The Task keeps the result. When the stopped Client session next starts, it gets one Message listing the Tasks that changed while it was down. A push never starts the Client session, and a deleted Client session gets nothing (C2).
- Q: Which Tasks does that one restart Message list? → A: Only the missed notifications of Q5: Tasks that reached a terminal or interrupted state while the Client session was stopped. Tasks that only moved to working are left out (C13).
- Q: Which addresses may a phase 2 URL Push target use? → A: The same addresses as the server bind rule of Q18: this machine or the Tailnet ranges only. Every other address is refused when the Push target is registered (C3).
- Q: When does `agent-deck message send` create a Task? → A: Only when the Client passes an expects-result flag, which sets the "expects a result" hint. Without the flag, no Task is created and the Client gets a direct Message back (C4). A Message that names a Task gets that Task back instead (C12, C21).
- Q: Where do an Agent Card's skills come from? → A: Phase 1 publishes one skill per Agent Card, built from the Role description, or from the session title and tool when there is no Role. The Role format does not change (C5).
- Q: What does an Agent Card carry when its Role has no description? → A: There is no card. Publishing an Agent Card backed by a Role needs a `spec.description` that is not blank, so agent-deck refuses publication with an error that names `spec.description` and builds no fallback for a Role that exists. `spec.description` stays optional when a Role is checked or run. A session with no Role at all keeps the title and tool fallback (C14).
- Q: Where does a Message's Receipt live? → A: In a Message record in the state database, kept for every Message, plain sends with no Task included. The record holds the Receipt of the latest delivery attempt, which is the Message's current Receipt, and a Task points to the Message that created it. When the optional `comms` ledger is on, each Receipt is also written there (C6, C9).
- Q: Which Message does a Task point to when later Messages name it? → A: Always the Message that created it. Later Messages carry the same Task id and join the Task's history without changing that link. The link is agent-deck's own state; over A2A the same facts show as `Message.taskId` and `Task.history` (C16).
- Q: How long does agent-deck keep a Message record? → A: Forever, like a Task (Q23). Every Message record stays in `state.db`, plain sends included, with no time-based expiry, so Task links and histories stay whole. The optional `comms` ledger keeps its own retention (C17).
- Q: Where is a start caused by a Message written? → A: As a new event on agent-deck's existing event stream, keyed by the started session, so `agent-deck events follow --session <id>` shows it. No new history table (C7).
- Q: How does a Message reach a pi session in phase 1? → A: It does not. pi is out of scope for phase 1: a Message to a pi session is refused as unsupported until pi has an adapter, and the bundled pi extension does not change (C8).
- Q: What happens to an ETA or Push target on a Message sent without the expects-result flag? → A: `agent-deck message send` refuses the Message before delivery, with an error that names the expects-result flag. Neither option creates a Task on its own. A plain Message with the start-if-stopped flag still starts a stopped Agent session and creates no Task (C10).
- Q: Does that refusal come before the Core daemon check and before a stopped Agent session starts? → A: Yes. The refusal is input validation, so its error names the expects-result flag before agent-deck checks for a running Core daemon, starts a stopped Agent session, creates a Task or delivers anything. The Q20 Core daemon check still applies to a valid Message that needs it (C18).
- Q: How does a Message that names a Task combine with the expects-result hint? → A: As in A2A, the Task id names an existing Task and wins over the hint, so the Message never creates a second Task. A Task in input required moves back to working, a submitted or working Task takes the Message with no state change, and a Task in a terminal state refuses it. A Task id that names no existing Task fails and creates nothing. New work in the same Context leaves out the Task id and follows the C4 opt-in rule (C12).
- Q: What happens when a Message names an existing Task and also sets an ETA or registers a Push target? → A: `agent-deck message send` refuses it, with or without the expects-result flag, before it delivers the reply, starts a session or changes the Task's settings. A reply that names a Task and sets neither continues that Task. Registering a Push target on a Task stays a separate step, and a send that creates a new Task keeps the opt-in flag rule (C20).
- Q: What does the Client get back when its Message names an existing Task? → A: A successful `agent-deck message send` returns that same Task in its current state, after the Task accepts the reply, so a Task that was waiting for input comes back as working. No extra Task is created, the delivery Receipt stays separate, and the C12 and C20 refusals still apply (C21).
- Q: Is a Message to a session whose Role has a blank `spec.description` delivered? → A: No. That session publishes no Agent Card (C14), so it is not an Agent session. `agent-deck message send` refuses the Message before delivery or Task creation, with an error that names the missing `spec.description`. Checking and running a Role, and the existing `agent-deck session send`, do not change (C22).
- Q: Does the card list fail when one session's Role has a blank `spec.description`? → A: No. `agent-deck session cards --json` lists the sessions that publish a card and leaves that session out, so discovery still works for every other session. `agent-deck session card <id> --json` on that session still returns the C14 error that names `spec.description` (C23).
- Q: Does a Task's history hold the Message that created it? → A: Yes, as its first entry, even though that Message named no Task id when it was sent. agent-deck includes it once, through the stored link to the creating Message, then the later Messages that name the Task id. The link is never overwritten, and the creating Message never appears twice (C24).
- Q: Do the Messages agent-deck sends about a Task count as replies to that Task? → A: No. The reply rule of C12 covers an incoming reply to an existing Task. The state change push, the ETA passed Message, the cancel push and the restart lists are notifications: they never resume or change a Task and add no turn to its history. A conversational Message behind a notification, such as the question of a Task in input required, stays in the history where it belongs and is not copied for the notification. The notification for a Task in input required leaves it waiting there, because a notification never counts as the reply (C25).
- Q: Does the refusal of a reply that names a Task and sets an ETA or a Push target come before the Core daemon check? → A: Yes. Like the C18 refusal, it is input validation, so its error never depends on whether a Core daemon runs. The Q20 Core daemon check still applies to a valid Message that needs it (C26).

### Session 2026-12-03

- Q: What happens when a Task's ETA passes while its Client session is stopped? → A: The Task is flagged overdue. The Core daemon checks the Client session when it handles the passed ETA, on its next pass or on its catch-up at start: if the Client session is stopped then, agent-deck neither queues an ETA reminder for it nor replays one when it starts again (C27). Its one restart Message still lists only the Tasks that reached a terminal or interrupted state while it was stopped (C13). A Client session running at that moment still gets the ETA Message.

## User scenarios and testing *(mandatory)*

Phase 1 covers user stories 1 to 5 inside one profile on one host. Phase 2 covers user stories 6 and 7.

### User story 1 - A Client session asks an Agent session for work and gets the result (Priority: P1)

A model session, for example a reviewer, asks another session in the same profile to do a piece of work. The request reaches the other session through its tool's Native intake, never by typing into its pane. The receiving session reports progress and the result on a Task, and the asking session is told when the Task is done.

**Why this priority**: this is the core loop every other story builds on, and it removes the pane-typing delivery that loses or garbles messages today.

**Independent test**: start two Claude sessions in one profile, send a Message that expects a result from one to the other, have the receiver complete the Task with an Artifact, and check that the sender gets exactly one plain Message naming the completed Task.

**Acceptance scenarios**:

1. **Given** two running sessions whose tools have a Native intake, **When** the Client session sends a Message that expects a result, **Then** agent-deck returns a Task in the submitted state at once and delivers the Message through the Native intake of the Agent session.
2. **Given** a submitted Task, **When** the Agent session moves it to working, **Then** the Client session receives no push.
3. **Given** a working Task, **When** the Agent session completes it with a text Artifact, **Then** the Client session receives one plain Message that names the Task and its completed state, and the Artifact is readable from the Task.
4. **Given** a Message that does not expect a result and names no Task, **When** it is sent, **Then** no Task is created and the Client gets a direct Message back.
5. **Given** a Client running `agent-deck message send` with a Message that names no Task, **When** it passes the expects-result flag, **Then** a Task is created; **When** it leaves the flag out, **Then** no Task is created.
6. **Given** an Agent session that cannot run the Task command, **When** it prints a Completion sentinel that names the Task, **Then** the Task moves to the reported terminal state.
7. **Given** a Task already in a terminal state, **When** a second report arrives by command or Completion sentinel, **Then** the Task keeps its first terminal state.
8. **Given** a Client running `agent-deck message send` without the expects-result flag on a Message that names no Task, **When** it sets an ETA or registers a Push target, **Then** the Message is refused with an error that names the flag, before any Core daemon check or session start, and no Task is created.

---

### User story 2 - An Agent session asks a question back (Priority: P1)

The Agent session needs more information before it can finish. It moves its Task to input required with a question, and the Client answers on the same Task.

**Why this priority**: without it, a blocked Task can only fail, and the Client must start the work over.

**Independent test**: have the Agent session move a Task to input required, reply from the Client session with a Message naming that Task, and check that the same Task returns to working.

**Acceptance scenarios**:

1. **Given** a working Task, **When** the Agent session moves it to input required with a question, **Then** the Client session receives one plain Message carrying the question and the Task id. That push leaves the Task in input required and adds no turn to its history.
2. **Given** a Task in input required, **When** the Client sends a Message that names the Task id, **Then** the same Task moves back to working, `agent-deck message send` returns that Task in the working state, and the Agent session receives the answer through its Native intake.
3. **Given** a Task in a terminal state, **When** a Client sends a Message that names it, **Then** the Message is refused and no Task is created.
4. **Given** a working Task, **When** a Client sends a Message that names it, **Then** the Agent session receives the Message, the Message joins the Task's history, and the Client gets the same Task back, still working.
5. **Given** a Task in input required, **When** a Client runs `agent-deck message send` with a reply that names the Task and sets an ETA or a Push target, **Then** the reply is refused, nothing is delivered, and the Task keeps its state and settings, with the same error whether or not a Core daemon runs.
6. **Given** a Task that a Message created and two later replies that name it, **When** the second reply joins the Task, **Then** the Task's history holds the creating Message once, first, and then the two replies in order.
7. **Given** a Task in input required, **When** agent-deck sends the ETA passed Message or a restart list of the Agent session or the Client session that names it, **Then** the Task stays in input required, keeps its ETA and Push targets, and no turn joins its history. When the ETA has passed, the Task is still flagged overdue.
8. **Given** a Task that reached a terminal state, **When** agent-deck pushes that state to the Client session or lists the Task in the Client session's restart list and, for a canceled Task, sends the cancel push to the Agent session, **Then** the Task keeps that state and no turn joins its history.

---

### User story 3 - A Script client follows a Task without polling (Priority: P2)

A deterministic process asks for work. A service registers a Push target so it hears about every terminal or interrupted state. A script with no listener gets or waits on the Task instead.

**Why this priority**: schedulers and CI drive much of the work, and they act on events, not on model chat.

**Independent test**: register a command Push target on a Task, complete the Task, and check that the command ran once with the Task id, the state and a delivery id; in a second test, run the wait command on a Task and check that it returns when the Task reaches a terminal state.

**Acceptance scenarios**:

1. **Given** a running Core daemon and a Message that registers a command Push target, **When** the Task reaches a terminal or interrupted state, **Then** agent-deck runs the command with the Task id, the state and one delivery id.
2. **Given** a Push target command that fails, **When** the Core daemon retries it, **Then** the retries follow the schedule in FR-024, and after 24 hours the push shows as abandoned on the Task and in the Core daemon log.
3. **Given** a repeated delivery, **When** the receiver sees a delivery id it already handled, **Then** the receiver can drop it, because agent-deck sends the same delivery id on every retry.
4. **Given** a script with no listener, **When** it runs the wait command on a Task, **Then** the command returns once the Task reaches a terminal or interrupted state.
5. **Given** a profile with no running Core daemon, **When** a Client sends a Message that creates a Task, with the expects-result flag and no Task id, and registers a Push target or sets an ETA, **Then** the Message is refused with an error that names `agent-deck daemon serve`.

---

### User story 4 - A Client discovers which sessions can take Messages (Priority: P2)

A Client lists the sessions that publish an Agent Card and reads one card to see what that session does.

**Why this priority**: a Client must know which sessions can receive Messages before it sends any.

**Independent test**: run the card list command in a profile with an Adopted Agent session, a session with no Adopted Agent, and a shell session, and check that the first two appear with the right names and the shell does not.

**Acceptance scenarios**:

1. **Given** a session owned by an Adopted Agent, **When** a Client reads its Agent Card, **Then** the card carries the name and description of that Adopted Agent's Role, and one skill built from the Role description.
2. **Given** a session with no Adopted Agent, **When** a Client reads its Agent Card, **Then** the card describes the session by its title and tool, with one skill built from them.
3. **Given** a session owned by an Adopted Agent whose Role has a blank `spec.description`, **When** its Agent Card is published, **Then** publication is refused with an error that names `spec.description`, and no fallback card is built.
4. **Given** a shell session or a session whose tool has no Native intake, **When** a Client lists Agent Cards, **Then** that session is absent, and a Message to it is refused with no Task created.
5. **Given** a session whose Role has a blank `spec.description`, **When** a Client runs `agent-deck message send` to it, **Then** the Message is refused before delivery with an error that names `spec.description`, and no Task is created.
6. **Given** a profile with that session and other sessions that publish a card, **When** a Client runs `agent-deck session cards --json`, **Then** the list carries the other cards and leaves that session out.

---

### User story 5 - Tasks stay truthful when sessions stop, restart, or run late (Priority: P3)

A Client can set an ETA, cancel a Task, and send to a stopped session. Session restarts and deletions are reflected on their open Tasks.

**Why this priority**: it keeps the Task record honest, but the core loop works without it.

**Independent test**: set a short ETA and let it pass; cancel a Task; delete an Agent session with an open Task; send a Message with the start-if-stopped flag to a stopped session. Check each outcome below.

**Acceptance scenarios**:

1. **Given** a Task with an ETA and a running Core daemon, **When** the ETA passes, **Then** a Client session running when the Core daemon handles the passed ETA is pushed one Message saying the Task passed its ETA, Script clients see the Task flagged overdue, and the Task state does not change. A Client session stopped at that moment gets no ETA Message, then or when it starts again, and its restart Message lists the Task only for a state change; the Task stays flagged overdue.
2. **Given** an open Task, **When** the Client cancels it, **Then** the Task moves to canceled and the Agent session is told by push.
3. **Given** an Agent session with open Tasks, **When** it restarts, **Then** it receives one Message listing its open Tasks.
4. **Given** an Agent session with open Tasks, **When** it is deleted, **Then** its open Tasks move to failed with the reason `agent session deleted`.
5. **Given** a stopped Agent session, **When** a Message with the start-if-stopped flag arrives, **Then** agent-deck starts the session, waits up to 60 seconds for its Native intake, delivers, and publishes an event naming the sender and the Task, if any, which `agent-deck events follow --session <id>` shows.
6. **Given** a stopped Agent session that does not come up within 60 seconds, **When** the wait ends, **Then** the Client gets a failed Receipt and the Task, if any, moves to failed with the reason `agent session did not start`.
7. **Given** a stopped Agent session, **When** a Message without the start-if-stopped flag arrives, **Then** it is refused with the text `session stopped` only.
8. **Given** a Core daemon that was stopped while it held pending reminders or pushes, **When** it starts again, **Then** it sends every ETA reminder that came due to a Client session that is running, as FR-025 says, and reruns every pending push.
9. **Given** a stopped Client session whose Tasks complete, **When** it next starts, **Then** it receives one Message listing those Tasks, and no push started it earlier.

---

### User story 6 - An external A2A client talks to agent-deck sessions (Priority: P3, phase 2)

Any client that speaks A2A 1.0.1 sends Messages to agent-deck sessions and follows their Tasks over any of the three A2A bindings.

**Why this priority**: it opens agent-deck to the wider A2A ecosystem, but phase 1 already serves agent-deck's own sessions.

**Independent test**: run the official A2A conformance kit against a test session on each binding and check that every required test passes.

**Acceptance scenarios**:

1. **Given** the A2A server and a valid Assistant token, **When** a client calls any A2A operation on any of the three bindings, **Then** the call reaches the same Task core that phase 1 uses.
2. **Given** a call with no token or a revoked token, **When** it reaches the A2A server, **Then** it is refused, even from the same machine.
3. **Given** an Agent session, **When** a client fetches its Agent Card from the A2A server, **Then** the card has the same content as the phase 1 card command prints, plus the three bindings and the bearer scheme.
4. **Given** a pull request that touches the A2A server, **When** CI runs, **Then** the conformance kit runs on all three bindings and any failed required test fails the job.

---

### User story 7 - A Client reaches another profile or another host (Priority: P4, phase 2)

A Client in one profile sends Messages to sessions of another profile, or of another machine on the user's Tailnet.

**Why this priority**: it widens reach beyond phase 1, which already covers one profile on one host.

**Independent test**: from one profile, call a second profile's A2A server with that profile's Assistant token; then bind a server to a Tailnet address and call it from another machine.

**Acceptance scenarios**:

1. **Given** two profiles on one machine, **When** a Client of the first calls the second profile's A2A server with the second profile's Assistant token, **Then** the call succeeds.
2. **Given** a server bound to a Tailnet address, **When** a client on another Tailnet machine calls it with a valid token, **Then** the call succeeds.
3. **Given** a bind address outside the local machine and the Tailnet ranges, **When** the server starts, **Then** it refuses that address.

---

### Edge cases

- **Message over 64 KB**: refused with a hint to write the content to a file and send its path (Q27).
- **Artifact over the per-Task cap**: refused with an error telling the Agent session to write a file and link it (Q11).
- **Unknown Context id**: a Message naming a Context id agent-deck never issued is refused (Q12).
- **Tool with no Native intake** (Gemini, Copilot, Cursor, Crush): the Message is refused until the tool gets an adapter (Q8).
- **pi session in phase 1**: unsupported, so the Message is refused and the session publishes no Agent Card (C8).
- **Role with a blank `spec.description`**: the session publishes no Agent Card. `agent-deck session card <id> --json` fails with an error that names `spec.description`, `agent-deck session cards --json` leaves the session out, and `agent-deck message send` refuses a Message to it before delivery or Task creation, with an error that names `spec.description`. The Role is still checked and run as before, and `agent-deck session send` does not change (C14, C22, C23).
- **Native intake fails after hand-off**: the Client gets a failed Receipt and nothing is typed into the pane as a fallback (Q8).
- **Two terminal reports race**: the first one wins and later ones change nothing (Q4).
- **A session other than the Agent session reports on a Task**: the change is accepted like the Agent session's own, and a terminal state still wins only if it comes first (C1).
- **Client session stopped when its Task changes**: no push starts it; on its next start it gets one Message listing every Task that reached a terminal or interrupted state meanwhile, and none that only moved to working (C2, C13).
- **Client session deleted before its Task changes**: the Task keeps the result and nobody is told (C2).
- **ETA passes while the Client session is stopped**: if the Client session is still stopped when the Core daemon handles the passed ETA, the Task is flagged overdue and no ETA Message is sent then or on the next start; the restart Message lists only state changes (FR-025, C13, C27).
- **URL Push target outside this machine and the Tailnet ranges**: refused when it is registered (C3; open: C11).
- **Client leaves out the expects-result flag**: the Message is delivered, no Task is created, and the Client gets a direct Message back (C4), unless it sets an ETA or registers a Push target, which is refused (C10, C20), or names a Task that accepts it and sets neither, which gets that Task back (C12, C21).
- **ETA or Push target without the expects-result flag, no Task named**: `agent-deck message send` refuses the Message at input validation, with an error that names the flag. No Core daemon check runs, no session starts, and no Task is created (C10, C18).
- **Message names a Task in a terminal state**: refused (C12).
- **Message names a Task id that does not exist**: the send fails and no Task is created (C12).
- **Message names a Task and a different Context id**: refused, as A2A requires. A Message that names only the Task id joins that Task's Context (C12).
- **Message names a Task and sets an ETA or a Push target**: `agent-deck message send` refuses it, with or without the expects-result flag. Nothing is delivered, no session starts, and the Task's settings stay as they were. The error is the same whether or not a Core daemon runs (C20, C26).
- **agent-deck notification that carries a Task id**: it never resumes or changes the Task and adds no turn to its history. It never moves a Task out of input required (C25).
- **`comms` ledger off**: every Message still gets its Receipt, kept in its Message record in the state database (C6, C9).
- **Push target command keeps failing**: the push is abandoned 24 hours after the first try (Q21).
- **Core daemon down when a Message creates a Task with an ETA or a Push target**: the Message is refused (Q20).

## Requirements *(mandatory)*

### Functional requirements

**Vocabulary and scope**

- **FR-001**: The feature MUST use the A2A 1.0.1 names verbatim: Message, Task, Artifact, Context and Task state (Q2).
- **FR-002**: Phase 1 MUST reach every session in the same profile on the same host, and no other (Q7).
- **FR-003**: Messages and Tasks MUST travel through new commands, proposed as `agent-deck message send` and `agent-deck task`. The existing `agent-deck session send` MUST keep its current behavior (Q22).

**Delivery**

- **FR-004**: agent-deck MUST deliver a Message to an Agent session only through its tool's Native intake: the Claude socket, the opencode 2+ queue or `codex queue`. Nothing is ever typed into a pane (Q8, C8).
- **FR-042**: Phase 1 MUST refuse a Message to a pi session as unsupported, without creating a Task, MUST NOT publish an Agent Card for it, and MUST NOT change the bundled pi extension (C8).
- **FR-005**: agent-deck MUST refuse a Message to a model tool with no Native intake, and to a shell session, without creating a Task (Q8). `agent-deck message send` MUST also refuse a Message to a session whose Role has a blank `spec.description`, because that session publishes no Agent Card (FR-031) and is not an Agent session. The refusal MUST come before delivery or Task creation, and its error MUST name the missing `spec.description`. Checking and running a Role, and `agent-deck session send`, MUST NOT change (C14, C22).
- **FR-006**: When a Native intake fails after hand-off, the Client MUST get a failed Receipt and no typed fallback (Q8).
- **FR-007**: agent-deck MUST refuse incoming Message text over 64 KB, with a hint to write the content to a file and send its path (Q27).
- **FR-008**: A Message with the start-if-stopped flag MUST start any stopped Agent session, whether stopped by hand or crashed, wait up to 60 seconds for its Native intake, then deliver. If the session does not come up, the Client MUST get a failed Receipt and the Task, if any, MUST move to failed with the reason `agent session did not start` (Q24, Q25, C4).
- **FR-009**: Every start caused by a Message MUST be published as a new event on agent-deck's existing event stream, keyed by the target session and naming the sender and the Task, if any, so `agent-deck events follow --session <id>` shows it, and agent-deck MUST NOT add a history table for it. Without the start-if-stopped flag, a Message to a stopped Agent session MUST be refused with the text `session stopped` only (Q25, C4, C7).

**Tasks and their states**

- **FR-010**: A Message that carries the "expects a result" hint in the agent-deck extension MUST become a Task in the submitted state, returned at once. A Message without the hint MUST get a direct Message back, unless FR-044 refuses it. `agent-deck message send` MUST set the hint only when the Client passes an expects-result flag, and never by default (Q3, C4). A Message that names a Task MUST follow FR-043 instead, whatever its hint (C12).
- **FR-011**: Any session, the Agent session included, MUST be able to move a Task to working, input required, completed or failed with the Task command. agent-deck MUST NOT check the caller (Q4, C1).
- **FR-012**: A Completion sentinel carrying a Task id MUST move that Task to the reported terminal state, for sessions that cannot run commands (Q4).
- **FR-013**: Terminal Task states MUST be final: the first terminal report wins (Q4).
- **FR-014**: Any session, the Client included, MUST be able to cancel a Task, which moves it to canceled and tells the Agent session by push (Q6, C1, C25).
- **FR-015**: A Message from any session that names a Task in input required MUST move the same Task back to working (Q26, C1). An agent-deck notification about the Task MUST NOT move it (FR-020, C25).
- **FR-043**: A Message that names a Task id is an incoming reply to that existing Task: it MUST go to that Task, and agent-deck MUST NOT create a Task for it, even when it carries the "expects a result" hint. A Task in input required MUST move back to working (FR-015). A submitted or working Task MUST accept the Message with no state change. A Task in a terminal state MUST refuse it. A Task id that names no existing Task MUST fail without creating a Task. The Message MUST join that Task's history (FR-041). A Message whose Context id differs from the named Task's Context MUST be refused, and a Message that names only a Task id MUST join that Task's Context, as A2A requires. To start new work in the same Context, a Client MUST leave out the Task id, and FR-010 then applies (C12). `agent-deck message send` MUST refuse a Message that names a Task and sets an ETA or registers a Push target, whatever its expects-result flag, before the FR-027 Core daemon check and before it delivers the Message, starts a session or changes the Task's settings (C20). This refusal is input validation, so its error MUST NOT depend on whether a Core daemon runs (C26). Registering a Push target on an existing Task MUST stay the separate FR-021 step (C20). A successful `agent-deck message send` that names an existing Task MUST return that same Task in its current state, after the Task accepts the Message, so a Task that was in input required comes back as working. The delivery Receipt MUST stay separate from that response (C21). This requirement MUST NOT apply to an agent-deck notification that carries a Task id, which FR-020 covers (C25).
- **FR-016**: When an Agent session is deleted, its open Tasks MUST move to failed with the reason `agent session deleted`. When it restarts, it MUST receive one Message listing its open Tasks (Q6, C25).
- **FR-017**: A timer MUST NOT change a Task state (Q6).

**Contexts and Artifacts**

- **FR-018**: agent-deck MUST create every Context id. A Message without a Context starts a new one and gets its id back; a Message naming an issued id joins it; an id agent-deck never issued is refused (Q12).
- **FR-019**: An Artifact MUST hold its text and data parts inline, under a cap of 64 KB per Task. A file part MUST be a link only, a `file://` path or an `https` URL, and agent-deck MUST never copy the file. A report over the cap MUST be refused with an error telling the Agent session to write a file and link it (Q11).

**Learning of Task changes**

- **FR-020**: agent-deck MUST push a plain Message to the Client session when its Task reaches a terminal or interrupted state, and never on working. FR-039 covers a stopped Client session (Q5, C2). This push, and the other Messages agent-deck sends about a Task under FR-014, FR-016, FR-025 and FR-039, are notifications, not replies under FR-043: they MUST NOT resume or otherwise change a Task and MUST NOT add a turn to its history. A conversational Message behind a notification, such as the question of a Task in input required, MUST stay in the Task's history where it belongs, and the notification MUST NOT add it again. A notification MUST NOT move a Task out of input required; a reply (FR-015), the Task command (FR-011), a Completion sentinel (FR-012), a cancel (FR-014) and deleting the Agent session (FR-016) still do (C25).
- **FR-039**: When a Task changes while its Client session is stopped, the Task MUST keep the change and agent-deck MUST NOT start the Client session. On its next start, the Client session MUST receive one Message listing the Tasks that reached a terminal or interrupted state while it was stopped, and MUST NOT list a Task that only moved to working. A deleted Client session MUST receive nothing (C2, C13, C25).
- **FR-021**: A Script client MUST be able to register a Push target per Task. In phase 1 the target is a command; phase 2 adds URL targets (Q9).
- **FR-040**: A phase 2 URL Push target MUST point at this machine or the Tailnet ranges, the same rule FR-038 sets for the server bind address. agent-deck MUST refuse any other address when the Push target is registered (C3; open: C11, phase 2 design).
- **FR-022**: agent-deck MUST run a Push target on every terminal or interrupted state with the Task id, the state and one delivery id, at least once, reusing the same delivery id on every retry (Q9).
- **FR-023**: `task get` and `task wait` MUST be available to scripts, hooks and CI with no listener (Q5, Q9).
- **FR-024**: The Core daemon MUST retry a failed Push target command after 30 seconds, then 1, 2, 4 and 8 minutes, then every 10 minutes, and give up 24 hours after the first try. A given-up push MUST show as abandoned in `agent-deck task get` and in the Core daemon log (Q21).

**ETA and the Core daemon**

- **FR-025**: A Client MUST be able to set an ETA in the agent-deck extension. When it passes, the Task MUST be flagged overdue for Script clients (Q6), and a Client session running when the Core daemon handles the passed ETA, on its next pass or on its catch-up at start, MUST be pushed one Message saying so, retried by the Core daemon (FR-026) on the FR-024 schedule and dropped after 24 hours, or once that Client session stops or is deleted, or the Task ends (C27, Q21). A Client session stopped at that moment MUST NOT get that Message, then or on its next start: agent-deck MUST NOT queue or replay it, and the restart Message of FR-039 lists only Task state changes (C13). The overdue flag comes from the passed ETA, not from that Message, which stays a notification under FR-020 (C25).
- **FR-026**: ETA reminders and push retries MUST run only in the Core daemon, one per profile behind its owner lock. The first push on a state change MUST run in the command that made the change (Q19).
- **FR-027**: A Message that sets an ETA or registers a Push target MUST be refused when the profile has no running Core daemon, with an error that names `agent-deck daemon serve`. A Task with neither MUST work without the Core daemon. On `agent-deck message send`, this check MUST run after the FR-044 input validation, and only on a Message that passes it (Q20, C18). The FR-043 refusal of a Message that names a Task and sets an ETA or registers a Push target MUST also come before this check, so its error never depends on whether a Core daemon runs. The check MUST still run on a valid Message that needs it (C26).
- **FR-044**: `agent-deck message send` MUST refuse a Message that names no Task and sets an ETA or registers a Push target when the Client leaves out the expects-result flag. FR-043 covers a Message that names a Task. The refusal is input validation: its error MUST name the expects-result flag, and it MUST come before the FR-027 Core daemon check, before a stopped Agent session is started, before a Task is created and before delivery (C18). agent-deck MUST NOT create a Task from an ETA or a Push target alone. A plain Message with the start-if-stopped flag MUST still start a stopped Agent session without creating a Task (C10, C20; open: C19, phase 2 design).
- **FR-028**: On start, the Core daemon MUST send every ETA reminder that came due while it was stopped to each Client session that is running (FR-025, C27) and rerun every pending push (Q20).

**Storage**

- **FR-029**: agent-deck MUST store Tasks in its own state database: Task state, Context, Artifacts and Push targets, which are delivery and lifecycle facts only (Q10). The same database holds a Message record for every Message (FR-041).
- **FR-041**: agent-deck MUST keep a Message record in its per-profile state database (`state.db`) for every Message, including a plain send with no Task, whether or not the optional `comms` ledger is on. The record MUST hold the Receipt of the latest delivery attempt, which is the Message's current Receipt. agent-deck MUST also write each Receipt to the ledger when the ledger is on (C6, C9). A Task MUST point to the Message that created it, and a later Message that names the Task MUST join the Task's history without changing that link. This link is agent-deck state; over A2A, the same facts MUST appear as `Message.taskId` and `Task.history` (C16). agent-deck MUST keep every Message record forever, plain sends included, with no time-based expiry. This rule MUST NOT change how long the `comms` ledger keeps its entries (C17). A Task's history MUST start with the Message that created it, even though that Message named no Task id when it was sent, included once through the stored link and followed by the later Messages that name the Task id. agent-deck MUST NOT overwrite that link or list the creating Message twice (C24).
- **FR-030**: agent-deck MUST keep every Task forever, finished ones included, with its Artifacts and Push target records (Q23).

**Discovery**

- **FR-031**: A session's Agent Card MUST be built from the Role of the Adopted Agent that owns it: its name, its description, and exactly one skill built from the Role description. A session with no Adopted Agent MUST use its title and tool for all three. The Role format MUST NOT change. A session with no Native intake MUST publish none (Q13, C5). Publishing an Agent Card backed by a Role MUST require a `spec.description` that is not blank: when it is blank, publication MUST fail with an error that names `spec.description`, and agent-deck MUST NOT build any fallback card. Checking and running a Role MUST keep `spec.description` optional (C14).
- **FR-032**: Phase 1 MUST offer `agent-deck session card <id> --json`, printing one A2A-shaped Agent Card, and `agent-deck session cards --json`, listing every session that publishes one (Q14). The list MUST leave out a session whose Role has a blank `spec.description`, so that session never fails discovery for the others, and `agent-deck session card <id> --json` on that session MUST return the FR-031 error that names `spec.description` (C14, C23).

**Phase 2: A2A server**

- **FR-033**: The A2A server MUST mount on the existing `agent-deck web` server and require an Assistant token, as a bearer header, on every call, local ones included. Each Agent Card MUST declare that bearer scheme (Q15).
- **FR-034**: The A2A server MUST speak JSON-RPC 2.0, gRPC and HTTP+JSON, each a thin router over the one Task core, all on the `agent-deck web` listener, and each Agent Card MUST list all three (Q16).
- **FR-035**: The A2A server MUST serve the same Agent Card content as phase 1, one card per Agent session under its own base address `/a2a/<session-id>/`, plus an index at `/a2a/` (Q14, Q17).
- **FR-036**: CI MUST run the official kit `a2aproject/a2a-tck` on every pull request that touches the A2A server, on all three bindings, keep its compatibility report as an artifact, and fail on any failed required test (Q17).
- **FR-037**: Other profiles MUST be reached only through each profile's own A2A server and token, with no merged server (Q18).
- **FR-038**: The A2A server MUST listen on the local machine by default, MAY bind to a Tailnet address, and MUST refuse any other non-local address (Q18).

### Key entities

- **Message**: one unit of communication between sessions. Carries text up to 64 KB, an optional Task id, an optional Context id, an optional start-if-stopped flag (open: C15, phase 2 design), and the agent-deck extension (the "expects a result" hint, an optional ETA). Every Message has a record in the state database, with or without a Task. Never deleted.
- **Task**: work one Agent session owns for one Client. Has an id, a Task state, a Context id, the Message that created it, a history that starts with the Message that created it and goes on with the later Messages that name it, Artifacts, Push targets, an optional ETA and an overdue flag. Never deleted.
- **Artifact**: the result of a Task. Inline text and data up to 64 KB per Task, plus file links.
- **Context**: an id issued by agent-deck that groups related Tasks and Messages.
- **Push target**: a command (phase 1) or URL on this machine or the Tailnet (phase 2) a Script client registers on a Task, with its delivery attempts and an abandoned flag.
- **Agent Card**: the A2A-shaped description of an Agent session, built from a Role or, when there is no Role, from the session's title and tool, with exactly one skill. A Role with a blank `spec.description` gets no card.
- **Receipt**: the existing evidence of how far one Message got, including the failed outcome. The Message record in the state database holds the latest attempt's Receipt, and the `comms` ledger also gets each Receipt when that is on.

## Success criteria *(mandatory)*

### Measurable outcomes

- **SC-001**: Zero Messages are delivered by typing into a pane, across every supported tool.
- **SC-002**: For every Task that reaches a terminal or interrupted state, its running Client session receives exactly one push Message for that state, and none for working. A stopped Client session receives one listing Message on its next start instead.
- **SC-003**: A Push target receives every terminal or interrupted state at least once, unless abandoned after 24 hours of failed retries.
- **SC-004**: A Message with the start-if-stopped flag reaches a stopped Agent session within 60 seconds, or the Client gets a failed Receipt.
- **SC-005**: Every Task created is still readable, with its Artifacts, after any number of restarts.
- **SC-006**: The A2A conformance kit passes every required test on all three bindings.
- **SC-007**: Every A2A call without a valid Assistant token is refused, including calls from the same machine.

## Assumptions

- **Decisions marked "proposed, open to correction"** in `decisions.md` hold as written until a later decision changes them: the command names (Q22), the first push running in the changing command (Q19), the catch-up on Core daemon start (Q20), the 64 KB Artifact cap (Q11), the gRPC transport and token metadata (Q16), the per-session base addresses (Q17), the Tailnet address ranges `100.64.0.0/10` and `fd7a:115c:a1e0::/48` (Q18), and the 60-second start wait (Q24).
- **The conformance kit accepts a base address with a path.** A spike checks this; if it fails, CI gives the test session its own port (Q17).
- **Existing agent-deck parts are reused**: the Claude socket transport, the Receipt evidence, the Completion sentinel, Adopted Agents and Roles, the `agent-deck web` server and its Assistant tokens, the Core daemon and its owner lock.
- **Work facts stay outside agent-deck.** Whoever drives the work keeps them and learns of changes through the push (Q10).

## Out of scope

- Messaging between hosts by gossip or peer to peer over a Tailnet.
- Revisiting who decides that a Message becomes a Task (Q3).
- Deprecating the Completion sentinel fallback (Q4).
- Native intake adapters for Gemini, Copilot, Cursor and Crush (Q8), and for pi (C8).
- A work tracker keeping a copy of Task facts (Q10).
- Retiring the typing path of `agent-deck session send` (Q22).
- Discovery of other hosts' servers (Q18).
