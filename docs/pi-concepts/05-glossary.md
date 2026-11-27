# 5. Glossary

Three alphabetical lists: general terms, `pi-durable` terms, and Chord terms. The section numbers point into
chapters 1 to 3. Words in `code font` are upstream identifiers.

Several words have two meanings, often one in each package. They are marked **(two meanings)**.

## General terms

| Term | Meaning |
|---|---|
| **At-least-once** | Repeat until the result is recorded. Never loses work; may duplicate an effect. (1.5) |
| **At-most-once** | Never repeat. After an interruption, stop and report. (1.5) |
| **Durable execution** | Keeping a computation's position in storage so that any later process can continue it. (1.1) |
| **Effectively-once** | At-least-once execution of idempotent effects: the result is as if it ran once. (1.5) |
| **Exactly-once** | One execution, guaranteed. Not achievable in general across a system boundary. (1.5) |
| **Idempotency key** | A stable identifier sent with a request so the receiver can recognise a repeat. (1.6) |
| **Idempotent** | Doing it twice has the same effect as doing it once. (1.5) |
| **Structured concurrency** | Concurrent work arranged as a tree, where a parent does not finish before its children and stopping a parent stops them. (1.9) |

## `pi-durable` terms

| Term | Meaning |
|---|---|
| **Abort handler** | The part of a task definition that runs instead of its phases once the task was asked to stop. It decides the outcome. (1.10) |
| **Abort mark** | The stored request to stop a task (`abortRequested`). It cascades to the work the task owns. (1.10) |
| **Admission** **(two meanings)** | Accepting a submission into a conversation, durably. `admit(tx, draft)` does it inside the caller's own commit. (2.4) |
| **Agent** | What a conversation runs with: model, tools, extensions, instructions, working directory. Stored as names; the *resolved agent* is those names looked up in the registry. (2.8) |
| **Background task** | A conversation-owned task that is a boundary for abort, idle waits and cascades. (1.9) |
| **Base, delta** | The two stored forms of a document write: a complete value, or a list of operations. (2.13) |
| **Batch** **(two meanings)** | The complete write list of one commit, as handed to storage. (2.15) |
| **Blocked** | A task whose code is missing, too old, or failed to migrate. Computed, never stored. (1.12) |
| **Boundary** | A point where queued input is placed into the transcript: `postTools` or `final`. (2.4) |
| **Busy, idle** | Whether a run is working on the conversation. (2.4) |
| **`cancel`** | A tool's optional cleanup function for external work that is live while none of its code runs. May run more than once. (2.7) |
| **Checkpoint** | A task's saved position: a JSON value tagged with a phase name. Replaced whole at each step. (1.3) |
| **`checkpointWhen`** | A document definition's rule for when to store a complete value instead of operations. (2.13) |
| **Code mode** | A tool through which the model writes a script that calls other tools. Restartable by deterministic replay. (2.17) |
| **Commit** | One atomic write of entries, records and document changes. (1.2) |
| **Compaction** | Replacing older context with a summary. History is kept. (2.11) |
| **Completing** | The status of a task whose outcome is decided while work it owns is still live. (1.9) |
| **Conformance suite** | Shared tests that define a correct storage backend or execution environment. (2.15) |
| **Context** **(two meanings)** | (a) The value passed to every call, carrying cancellation and a telemetry span. (3.2) (b) What the model sees, derived from the transcript. (2.3) |
| **Continue** | A submission that starts a run without a new message. (2.4) |
| **Control** | A tool result's request to `terminate` the run, `handoff` to a fresh context, or `addTools`. (2.5) |
| **Conversation** | A transcript scope. It can be forked from another, and can be owned by a task. (2.2) |
| **Deferred commit** | A commit shown at once and stored within a bounded delay. Only for cheap-to-lose progress. (1.2) |
| **Deferred response** | A model response the provider will deliver later; the generation sleeps and polls a handle. (2.6) |
| **Deferred tool** | A tool not offered to the model until a search tool loads it. (2.7) |
| **Document** | Typed JSON state stored beside the transcript and changed in commits. (2.13) |
| **Document address, incarnation** | The logical identity (kind, scope, key), and one lifetime at that address. (2.13) |
| **Draft** | The editable form of a document inside a commit. It stops working when the commit callback ends. (2.13) |
| **Durable task** | A unit of work whose progress is a stored state machine. (1.3) |
| **Durability receipt** | Storage's statement that one batch is durable, with its sequence number. Publication comes after. (2.15) |
| **Early signal** | A signal value delivered before the task parks on its key. It is kept. (1.8) |
| **Effect sandwich** | Commit the intent, perform the effect, commit the outcome. (1.5) |
| **Entry** | One immutable transcript record. (2.2) |
| **Environment** | The per-call object through which tools reach files and processes. (2.7) |
| **Extension** | A named bundle of tools, prompt sections, hooks, wrappers and task definitions. (2.8) |
| **`faulted`** | An outcome the scheduler writes when task code broke the contract. (1.13) |
| **Fold** | Merging operation batches that are waiting for a slow consumer. (2.14, 3.2) |
| **Follow-up** | Queued input that waits for the current answer and starts the next run. (2.4) |
| **Fork** | A conversation that shares a parent's history up to one entry. Also a document's policy for what a fork starts with. (2.3, 2.13) |
| **Gate** | A pre-execution hook that parks a tool call, for example until someone approves it. (2.9) |
| **Generation task** | The built-in task for one model turn (`pi.generation`). (2.5) |
| **Group commit** | Sending several commits to storage in one call, each still atomic with its own sequence number. (2.15) |
| **Handoff** | A reset requested by a tool, with the run continuing in the new context. (2.11) |
| **Handover** | Moving a running task to newly installed code at a phase boundary. (1.12) |
| **Harness** | A Session plus the scheduler and agent machinery. The object a program opens. (1.2) |
| **Head** | A marker on an entry saying where the model's context now starts. (2.3) |
| **Hook** | A question a task asks its conversation's selected extensions before it commits a decision. The built-in tasks define the standard ones. (2.9) |
| **Hook task** | A durable task that a generation hook asks for, owned and awaited by the generation. (2.9) |
| **Host** **(two meanings)** | The program that embeds the harness. (2.16) |
| **Inbox** | The built-in document holding a conversation's queued submissions. (2.4) |
| **Intent** | The commit that records what is about to be done, before it is done. For a tool call: the final arguments and replay policy. (1.5, 2.5) |
| **Invocation** | One in-memory run of a task's code. Disposable. (1.3) |
| **Join policy** | How a waiting task treats the tasks it waits for: `allSettled`, `failFast`, `any`. (1.9) |
| **Journal** | Code mode's stored list of results already handed to the script. (2.17) |
| **Line** **(two meanings)** | The mutation line: the Session's queue that runs commit callbacks one at a time. (1.2) |
| **Live document** | `pi.live`: the current run, the streamed answer, tool slots, failure notes. (2.5) |
| **Memo** | A named value in a task record where the first writer wins. (1.6) |
| **Nested call** | A tool call made by a running tool. Identified by (caller, key). (2.7) |
| **`notify`** | A submission option that delivers its settlement to a task as a signal. (2.12) |
| **Observer** | A synchronous subscriber that sees every change inside a commit's publication. (2.14) |
| **`orphaned`** | The outcome of a task aborted while its code was unavailable. (1.12) |
| **Outcome** | How a task ended: `completed`, `failed`, `aborted`, `faulted`, `orphaned`. (1.13) |
| **Owner** | The conversation or task a task belongs to; the task a conversation belongs to. (1.9) |
| **Park** | To commit a `waiting` or `sleeping` state and end the invocation. Also the value a tool returns to do so. (1.7, 2.7) |
| **Partial** | The stored snapshot of an answer being streamed. (2.6) |
| **Phase** | One named step of a task. Its handler runs from the top after any restart. (1.3) |
| **Pinning** | Work in progress keeping the code it started with during a reload. (2.8) |
| **Publication** | Updating memory and telling observers about a stored commit, in commit order. (1.2) |
| **Reconciliation** | What opening a storage does to tasks: `running` goes back to `pending`, and counts a restart. (1.11) |
| **Registry** **(two meanings)** | The ordered set of installed extensions. Never stored. (2.8) |
| **Replay policy** | A tool's declaration of whether a cut-off execution may run again: `safe` or `unsafe`. (2.7) |
| **Report** | A contained failure handed to the host's callback. (2.16) |
| **Request id** | A caller-chosen id that makes a submission idempotent. (2.4) |
| **Reservation** | The scheduler's commit that makes a task `running`. It records the wake reason and applies migration. (1.4) |
| **Reset** | An entry that starts a new context. (2.11) |
| **Restart count, restart limit** | Consecutive crash cut-offs of a task, and the number at which it ends instead of rerunning. (1.11) |
| **Run** | The turns from an admitted input to the final answer. (2.5) |
| **Section** | A named function that renders one block of the system prompt. (2.10) |
| **`seq`** | A commit's sequence number. Strictly increasing, gaps allowed. (2.2) |
| **Session** | One open storage plus the queue all changes go through. (1.2) |
| **Settings** | The host's policy, read at each use and never stored. (2.8) |
| **Signal** | A typed JSON value delivered from outside to a live task, under a key. (1.8) |
| **Signal key** | The name of one wait. It is empty, holds a value, is consumed, or is expired. (1.8) |
| **Slot** | A tool call's row in the live document: status, bounded output, details. (2.5) |
| **Steer** | Queued input that joins the work in progress after the current tool round. (2.4) |
| **Step rule** | The check after every phase: a new state, or the task is faulted. (1.4) |
| **Storage** | The persistence backend behind the Session. (2.15) |
| **Submission** | The durable form of "please do this": an input, a write, or a continue. (2.4) |
| **System entry** | A transcript entry that patches the system prompt or the tool list. (2.10) |
| **Task graph** | The view of every live task and its owner link. (2.14) |
| **Terminal** | The final status of a task. The record is the durable receipt of its outcome. (1.4) |
| **Tool round** | All the tool calls of one model answer. (2.5) |
| **Tool task** | The built-in task for one tool call (`pi.tool`). (2.5) |
| **Turn** | One model response and its tool calls. (2.5) |
| **View** | A value assembled from several sources for display: the conversation view, the task graph. (2.14) |
| **Wake reason** | Why parked work runs again: `time`, `expired`, `signal`, `tasks`. (1.7) |
| **Wake report** | The harness telling its host whether a process is needed now, and when next. (1.7) |
| **Watch** | An asynchronous subscription: the value, then the newest value plus operations per change. (2.14) |
| **Window** | The bounded slice of transcript entries a conversation view carries. (2.14) |
| **Wrapper** | A decorator of a tool or prompt section by name, applied to whichever implementation is selected. (2.8) |

## Chord terms

| Term | Meaning |
|---|---|
| **Address, host kind** | One addressable host, and the named family it belongs to. (3.4) |
| **Admission** **(two meanings)** | A per-caller decision made before an object's factory runs: allow or deny. (3.4) |
| **Adopt, adoption** | Switching memory to a prepared or committed value. The only change of authority. (3.2, 3.6) |
| **Archive** | A complete export of a store. (3.4) |
| **Attempt** | One activation of an object on one version of its code. (3.3) |
| **Batch** **(two meanings)** | A host's single synchronous unit of adopting changes and notifying consumers. (3.8) |
| **Contract** | An object type: name, version, params, members. A runtime value. (3.3) |
| **Derive** | A pure value computed from watchables. (3.4) |
| **Document** | A named JSON value owned by one object. The same engine idea as the durable one. (3.3) |
| **Event** | A fire-and-forget member, delivered at most once. (3.4) |
| **Facet** | A plugin's declarations for one kind of host. (3.3) |
| **Factory** | A synchronous function without effects that declares an object's parts. (3.3) |
| **Fate** | What a reload does to each object of a changed or removed plugin: ended, retried, restarted, or parked. (3.6) |
| **Fingerprint** | A hash of a contract's or schema's normalised shape, to catch "same version, different shape". |
| **Host** **(two meanings)** | One participant in the application: a server, a worker or a client. (3.3) |
| **Host-lifetime object** | A local object with empty params, living as long as its host. The only home for persisted data. (3.4) |
| **Incarnation** | A fresh id for each start of a host. (Durable uses the same word for one lifetime of a document.) (3.4) |
| **Job** | Owned work that outlives the call that started it: intent, run, finish. (3.7) |
| **Line** **(two meanings)** | An object's queue of transactions. (3.3) |
| **Link** | An ordered two-way message channel between two hosts. (3.3) |
| **Live query** | A bounded query over an object's table that stays current. (3.4) |
| **Native** | An outside resource an object opens and closes. (3.4) |
| **Old work** | Calls running at a reload, which finish on the old code. (3.4) |
| **Operation** | One structural edit to a JSON value. Seven kinds. (3.2) |
| **Outbox** | The ordered log of a store's writes, for copying elsewhere. (3.4) |
| **Plugin** | A named, independently reloadable unit of code. (3.3) |
| **Principal** | The application's typed "who is calling", stamped by links. (3.3) |
| **Reference** | The only handle to an object. Keeps it alive; survives drops and reloads. (3.3) |
| **Registry** **(two meanings)** | An extension point whose owner composes plugins' contributions into one value. (3.3) |
| **Relay** | A host forwarding requests it cannot serve. (3.4) |
| **Reload, rollout** | Replacing a plugin's code in a running host, and applying that host by host. (3.6) |
| **Replica** | Anything that reaches the same value by applying the same operations in order. (3.2) |
| **Root scope** | A call scope for code outside objects. (3.4) |
| **Route** | A host's rule for reaching hosts of a kind. (3.4) |
| **Routine** | An object's standing behaviour: a reaction to each value of a source, or a function that runs once the object is live. Written as an idempotent reconciler. (3.4) |
| **Seal** | Closing an attempt so it accepts no new work. (3.4) |
| **Store** | A host's one transactional database. (3.3) |
| **Tracker** | The authority for one JSON value: begin a change, prepare, adopt. (3.2) |
| **Watchable** | A JSON value that can be watched. (3.4) |
