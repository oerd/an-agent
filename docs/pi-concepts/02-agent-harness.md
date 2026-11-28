# 2. The agent built on durable tasks

Chapter 1 described the kernel: commits, tasks, parking, ownership. This chapter describes how `pi-durable` builds a
tool-calling agent out of that kernel. It is reference material; read chapter 4 first if you want the story.

## 2.1 The layers

Each layer depends only on the ones below it. Upstream's code is not perfectly strict about that, but the separation
is clear, and a port can mirror the layering without mirroring any code.

| Layer | Owns | Does not know about |
|---|---|---|
| **Storage** | Atomic batches, id allocation, ordered scans, replaying a document's operations. Several backends behind one contract. | Whether a write is a valid step. It trusts the Session for meaning. |
| **Session** | The mutation line, transactions, documents in memory, publication. | Tasks running, agents, models. |
| **Scheduler** | Reserving tasks, running invocations, the step rule, recovery at open, the abort cascade, restart counts, wake computation. | Task kinds. The harness hands it a few callbacks for its built-in kinds. |
| **Harness** | Submissions and the inbox, the registry, resolving a conversation's agent, the system prompt, deriving model context, the views. | Provider specifics, which live in the model library. |
| **Built-in tasks** | Three state machines: generation (a model turn), tool (one tool call), compaction (a summary). The live-state document. | |
| **Extensions** | Tools, prompt sections, hooks, your own tasks. | |
| **Testing** | Executable contracts ("conformance suites") for storage backends and execution environments. | |

## 2.2 Records

Storage holds five kinds of record.

| Record | Fields that matter | Mutable? |
|---|---|---|
| **Conversation** | Optional parent (a conversation and the entry it forked at). Optional owner (the task that owns it). | Created once. |
| **Entry** | One transcript record: `kind`, optional `model` messages (what the model sees), optional `data` (application data), optional `head`, optional `edits`, and the task that wrote it. | Never. |
| **Submission** | Something handed to a conversation that can be waited for (section 2.4). | Replaced as a whole. |
| **Task** | Chapter 1. | Replaced as a whole. |
| **Document** | Typed JSON state stored beside the transcript (section 2.13). | Through operations. |

Ids are plain numbers from **one counter shared by every record type**, so id order is creation order and no id is
ever reused. Each commit also gets a **sequence number** (`seq`) that strictly increases and may have gaps. The root
conversation has the reserved id 1.

## 2.3 The transcript and the model's context

A conversation is a transcript of immutable entries. Built-in entry kinds are `pi.user`, `pi.assistant`,
`pi.tool-result`, `pi.system`, `pi.reset` and `pi.compaction`. An application adds its own kinds, which must not
start with `pi.`.

**The raw transcript is not what the model sees.** The model's context is *derived* from it:

1. Find the newest entry that carries a **head**. A head says "context now starts at entry X". Everything before X
   stays in storage but leaves the context. Resets and compaction summaries are head entries.
2. Apply **edits**. An entry can carry edits that omit or replace the messages of an earlier entry; the newest edit
   for a target wins.
3. Put each assistant message's tool results directly after it, in call order. Provider protocols require it.
4. Invent an error result for any tool call that has none (after a fork or an interruption), and drop results whose
   call is missing.
5. Leave out entries with no model messages, and assistant messages that were aborted, failed, or deferred.

A **fork** is a conversation whose parent link names another conversation and one of its entries. It sees the
parent's entries up to that point, then its own.

## 2.4 Handing work in: submissions and the inbox

A **submission** is the durable form of "please do this". There are three types.

| Type | Meaning |
|---|---|
| `input` | A user message to be answered. |
| `write` | Append an entry without asking the model anything. |
| `continue` | Start a run on the context as it is, with no new message. Used after a run that ended without an answer. |

Each type has its own path through the statuses:

- An input goes `queued`, then `placed` (its entry is in the transcript), then `done`. A `done` input names both its
  own entry and the entry that answers it.
- A write goes `queued`, then `done`. It is never `placed`.
- A continue starts `placed` and is never queued.

Any of them can instead end `unanswered` with a reason. Reasons include `aborted`, `reset`, `model_error`, `no_model`,
`interrupted`, `restart_limit`, `turn_limit`, `nothing_to_answer`, `stale` and `run_failed`.

**Idempotent admission.** A submission can carry a `requestId`. Admission checks it, per conversation, before writing
anything. Submitting again with the same id returns the existing submission. A caller that timed out or crashed can
therefore simply resubmit.

**Busy conversations.** A conversation is *busy* while a run is working. Input that arrives then is queued in the
conversation's **inbox** (a built-in document) in one of two modes:

- **Steer**: joins the work in progress, after the current round of tool calls.
- **Follow-up** (the default): waits for the answer and starts the next run.

The caller can also ask for rejection instead (`whenBusy: "reject"`, `whenIdle: "reject"`).

**Boundaries.** Queued items are *placed* into the transcript only at two points:

| Boundary | When | Places |
|---|---|---|
| `postTools` | After a round of tool calls | Every queued write, and the first queued steer. |
| `final` | When the run has answered | Every queued write, the first queued steer and the first queued follow-up. A follow-up starts the next run. |

"The first" is the default. Two settings make a boundary place every queued steer, or every queued follow-up, at once.

A write that only shows something (a kind and data, nothing the model sees) is appended at once, even mid-run.

**Admission inside your own commit.** `admit(tx, draft)` performs admission as part of a commit the caller is already
making. A host can check its own state, admit the input, and record what it did, all atomically.

**After a failure.** A run that fails leaves the items queued behind it in the inbox. A setting chooses whether they
wait for the next input (the default), start the next run, or are withdrawn.

## 2.5 A run is a chain of tasks

- A **turn** is one model response and the tool calls it makes.
- A **run** is the turns from an admitted input to the final answer.

A run is **not one task**. Each turn is its own generation task. The run's identity lives in the live document: a
`run` field that names the generation currently responsible and the inputs it must settle. When a turn's tool calls
finish, the generation hands that field to a successor generation.

```mermaid
sequenceDiagram
  participant H as Host
  participant G1 as Generation task, turn 1
  participant TT as Tool tasks, one per call
  participant G2 as Generation task, turn 2
  participant T as Transcript
  H->>T: submit(input) appends the user entry
  G1->>T: system entry, only if the prompt changed
  G1->>T: assistant entry with tool calls
  G1->>TT: creates them, owns them, waits for them
  TT->>T: tool-result entry, one per call
  TT-->>G1: all have ended
  G1->>G2: hands over the run
  G2->>T: assistant entry with the answer
  G2-->>H: the submission is done
```

**The generation task** (`pi.generation`), one turn:

| Phase | What it does | If the process dies here |
|---|---|---|
| `prepare` | Checks there is a model and something to answer, checks context size, works out the system prompt. | No effect ran. It reruns. |
| `request` | Sends the request, streams the answer, classifies the result in one commit. | The attempt counts as failed. Any stored partial becomes an aborted entry. |
| `retry` | A durable sleep for the backoff, then back to `prepare`. | Nothing was running. |
| `poll` | A durable sleep, then fetch a response the provider deferred. | If it died during the fetch, the attempt counts as failed and the retry polls the same handle; the request is not resent. If it was only asleep, nothing is charged. |
| `tools` | Waits for the round's tool tasks, then ends the round. | The wait simply resumes. |
| `afterTools`, `yield`, `drain` | Wait for tasks that hooks asked for (section 2.9), then place queued input and end or continue the run. | The wait resumes. |
| `finish` | Asks the after-run hooks and creates the tasks they name. | It reruns and asks the hooks again; nothing had been created yet. |

**The tool task** (`pi.tool`), one call:

| Phase | What it does |
|---|---|
| `call` | Resolves the tool, validates the arguments, runs the pre-execution hooks, commits **intent**, executes, runs the post-execution hooks, commits the result. All in one handler. |
| `execute` | *Reached only by recovery.* A task found here was cut off after intent, so the effect may have happened. |
| `parked` | The call returned a park. On wake it commits intent again, now with the wake reason, and executes again. |

**The compaction task** (`pi.compaction`): `select` (choose what to summarise), `summarize` (one model request),
`retry` (durable backoff).

**Tool rounds.** A round is all the calls of one answer. Calls run in parallel unless a setting or one of the called
tools requires them in sequence. A tool result can carry a **control**:

- `terminate`: end the run without another model request, if every result of the round asks for it.
- `handoff`: reset the context to a note and continue the run in the new context.
- `addTools`: make more tools available to the model.

A conversation can cap the number of rounds in one run (`maxTurns`). The round that reaches the cap still runs its
tools; then the run ends as failed with reason `turn_limit`.

**The live document** (`pi.live`) holds what a late-joining UI needs: the current run, the answer being streamed, a
**slot** per tool call (status, bounded output, details), running compactions, and why the last run ended without an
answer. Everything a UI shows is committed state; there is no separate event stream.

## 2.6 Surviving a model request

The effect sandwich applied to a model call:

- A request attempt **pins** its model, options and the newest entry it includes. Changes made meanwhile apply to the
  next attempt.
- The streamed answer is written as throttled deferred commits (about every 100 ms).
- **Every model response becomes an entry**, including failed attempts with their error text and usage.
- **A crash during a request is a failed attempt** under the retry policy. Whatever partial answer was stored becomes
  an aborted entry: it stays in the history and in the cost totals, and is excluded from later requests. With no retry
  left, the run ends `interrupted`.
- **A retry is not a loop inside a phase.** It is: write the error entry, sleep durably, prepare again.
- **A close is not a crash.** A request stopped by a clean close is sent again without being charged.
- **A context that is too long** triggers one compaction and one retry.

## 2.7 Tools

A tool is a name, a description, a parameter schema and an `execute` function, plus optional declarations: a schema
for structured output, a replay policy, a `cancel` function, who may call it, and whether it is deferred.

**The call pipeline.**

```mermaid
flowchart LR
  subgraph before["Before intent"]
    direction TB
    offered["check the tool<br/>was offered"] --> validate1["validate arguments"]
    validate1 --> hooks["beforeTool hooks"]
    hooks --> validate2["validate again"]
  end
  intent[["COMMIT INTENT"]]
  subgraph after["After intent"]
    direction TB
    env["build the<br/>environment"] --> run["execute"]
    run --> afterHooks["afterTool hooks"]
  end
  result[["COMMIT RESULT"]]
  before --> intent --> after --> result
```

The intent commit stores the final arguments and the replay policy.

**Result channels.** A result is more than text:

| Channel | For |
|---|---|
| `output` | The model. |
| `structuredOutput` | Programs that call the tool (other tools, scripts). Validated against the tool's schema. |
| `details` | User interfaces. |
| diagnostics | Remarks for the model that are kept apart from the data. |
| `usage` | Cost accounting. |
| `control` | `terminate`, `handoff`, `addTools`. |

**What a crash does to a tool call.** This is the centre of "idempotent execution" for an agent.

| Cut off when | Tool declared replay-`safe` | Otherwise (the default) |
|---|---|---|
| Before intent | The whole `call` phase reruns, hooks included. | The same. |
| After intent, first run | `execute` runs again with the stored arguments. | An `interrupted` error result is written from the stored partial output. The model decides what to do. |
| After intent, in a run that followed a wake | `execute` runs again with the stored wake and checkpoint. | `cancel` runs, then `interrupted`. |
| While parked | No tool code runs. The park stands. | The same. |
| Too many times in a row | A `restart_limit` error result. | The same. |

Two details are easy to miss. A rerun needs *both* the policy stored at intent and the tool's current declaration to
say `safe`. And a clean close is as final as a crash here: a replay-unsafe execution that was stopped is never
repeated.

**A thrown error versus an error result.** Throwing gives the model an error result and ends the tool task `failed`,
which aborts anything the call owns. Returning a result marked as an error completes the task, and what it owns
survives. The run continues either way.

**Nested calls.** A tool can call another tool. The nested call is its own tool task, owned by the caller's task, and
its result goes to the caller instead of the transcript. Each nested call has a **key**: its position among the
caller's calls, or an explicit name. The pair (caller, key) identifies at most one nested task, so a replay-safe
caller that reruns gets back the calls it already made. A caller never finishes before its nested calls.

**Parks.** Instead of a result, `execute` may return a park: sleep until a time or a signal, or wait for tasks the
call owns. On wake, `execute` runs again from the top with the same arguments, told why it woke and given back the
checkpoint it parked with. `cancel` cleans up external work when a parked call is stopped. Chapter 4 walks through
one.

**Who may call a tool.** A tool declares its callers: the model, other tools, or both. A conversation can narrow which
tools the model is offered without taking them away from other tools. A **deferred** tool is not offered until a
search tool loads it, which keeps very large tool sets out of the prompt.

**Results the harness writes itself.** Each carries a code:

| Code | Meaning |
|---|---|
| `tool_unavailable` | The name does not resolve, or the model called a tool it was not offered. |
| `invalid_arguments` | The arguments failed the schema. |
| `blocked` | A pre-execution hook refused the call. |
| `interrupted` | Cut off after intent and not safe to rerun. |
| `abandoned` | Dropped after a restart, because whatever was waiting for it in memory did not resume. |
| `restart_limit` | Cut off too many times in a row. |
| `aborted` | Stopped by its abort handler. |
| `invalid_park` | The park broke a rule. |
| `tool_error` | `execute` threw. |

Separately, context derivation (section 2.3) invents an error result for a call that has none. That result is marked
`missing_result`, is never stored, and is not written by any tool task.

**The environment.** Built-in tools reach files and processes only through a per-call **execution environment** that
the host builds from the conversation's id and working directory. The same tools therefore work against a local
directory, a container per conversation, or another machine.

## 2.8 Extensions, the registry and the agent

- An **extension** is a named bundle of tools, prompt sections, hooks, wrappers and task definitions.
- The **registry** is the ordered set of extensions the running program installed. It is never stored. Installing a
  name that is already installed replaces it in place.
- A conversation's **agent** is what it runs with: model, thinking level, selected extensions, tools, instructions,
  working directory, turn limit, compaction policy. It is stored *as names* in a built-in document.
- The **resolved agent** is a pure function of those names, the registry, and the host's settings.

The timing rules make hot reload safe:

- The scheduler takes one immutable **snapshot** of the registry per phase. Work inside a phase sees one consistent
  set of code.
- A running tool call finishes on the implementation it started with (**pinning**).
- The next phase, request or call uses the new code.
- A stored name that no longer resolves is skipped, not an error. Installing it again restores it.

**Settings** are the host's policy (retry, compaction thresholds, progress intervals, restart limit, and so on). They
are never stored; they are read again at each use, so a host can back them with a live settings file.

## 2.9 Hooks

A **hook** is a question a task asks extensions before it commits a decision. Hooks are a general feature of task
definitions; the built-in tasks declare the ones below. Handlers come from the selected extensions and run in
extension order.

| Hook | Asked by | May answer |
|---|---|---|
| `beforeRequest` | generation | Replace the messages of this one request. |
| `beforeProviderRequest` | generation | Replace the provider request body. |
| `afterResponse` | generation | Observe the response. |
| `onYield` | generation, when the model has answered | Continue the run with another user message, or name tasks that decide whether the answer stands. |
| `afterTools` | generation, after a tool round | Name tasks to run before the round ends. |
| `afterRun` | generation, after the run answered | Name tasks to run before the run ends, such as tests after edits. |
| `beforeTool` | tool | Let the call pass, rewrite its arguments, block it, or make it wait. |
| `afterTool` | tool | Replace the result. |
| `beforeCompact` | compaction | Decline, or supply the summary. |

The rules that keep hooks compatible with durability:

- **Hooks cannot commit.** They read committed state and return an answer. Anything they write elsewhere is an
  external effect and must be idempotent.
- **A hook can run again**, if a crash falls before the commit that would have used its answer.
- **Only `beforeTool` may park.** A hook that makes a call wait is a **gate**, for example "wait until a person
  approves". Every wake asks every gate again from the top, so a gate memoizes its deadline.
- **Generation hooks never park**, because rerunning a phase would repeat a model request. They return **hook tasks**
  instead: ordinary durable tasks that the generation owns and waits for, and which can themselves sleep on a signal.

## 2.10 The system prompt lives in the transcript

The system prompt is built from the selected extensions' **sections**: named functions that each render one block of
text. The stored form is the notable part:

- The prompt is recorded as `pi.system` entries, and each is a **patch**: sections added, replaced or removed, and
  tools removed or added.
- Replaying those entries in order yields the prompt and the tool list. Nothing else stores them.
- Before each request the harness compares what the sections render to now with what the transcript already shows,
  and appends only the difference.

The reason is cost. Model providers cache a prompt prefix; resending an unchanged prompt keeps the cache warm. A
section whose text changes on every request, such as the current time, defeats that.

## 2.11 Managing context: reset, handoff, compaction

- **Reset** starts a new context. Older entries stay in storage; the model no longer sees them. A reset may carry a
  handoff note that the new context starts from.
- **Handoff** is the same reset requested by a tool, with the run continuing in the new context.
- **Compaction** summarises older entries and appends a summary entry whose head points at the first entry it keeps.
  It never deletes history.

Compaction has three triggers: `manual`, `threshold` (the context is close to the model's window) and `overflow` (the
provider rejected a request as too long). Close to the limit, the next request waits for the compaction. Earlier than
that, a compaction runs in the background while the conversation keeps working. A summary that would cut *before* the
start of the current context is discarded as `stale`, so when several are in flight the furthest cut wins.

## 2.12 More conversations: forks and subagents

A harness holds many conversations. Besides forks (section 2.3), a conversation can be **owned by a task**, and that
is how subagents work. Upstream shows three shapes:

| Shape | How it works |
|---|---|
| **Foreground** | A tool creates a child conversation owned by its own task, submits the job to it, and waits. On a rerun it finds the same child through the owner index and the same submission through a request id derived from its task id. |
| **Parked** | The same, but the tool submits with a notification target and sleeps on the built-in "submission settled" signal. The tool call holds no invocation of its own. A process is still needed while the child works, and none once the child is parked too. |
| **Background** | A background task owns each child conversation, so the parent's Stop does not reach it. Separate reporter tasks deliver each message and post the answer back to the parent as a follow-up. |

A child conversation starts as a copy of its owner's agent. The copy is made once and does not follow later changes.

## 2.13 Documents

A **document** is typed JSON state stored beside the transcript and changed in commits. Its definition carries:

| Field | Meaning |
|---|---|
| `kind`, `version` | Name and schema version. |
| `scope` | `session`, `conversation`, or `task`. A task's documents are retired in the commit that ends the task. |
| `history` | `latest` keeps only the current value; `rewindable` keeps history so a past value can be read. |
| `fork` | What a forked conversation starts with: `initial` (a fresh value), `current` (the parent's value now), or `asOf` (the parent's value at the fork point). |
| `initial()` | The first value. |
| `migrate` | Upgrades a stored value from an older version, when it is next accessed. Nothing is migrated in a sweep at open. |
| `checkpointWhen` | Required. Decides when a write is stored as a complete value instead of a list of operations. |

How a change is made and stored:

- Inside a commit, code receives a **draft** of the document and edits it like ordinary data. The edits are recorded
  as **operations** (set a field, delete, append to a string, splice an array, and so on).
- The draft stops working the moment the commit callback finishes. Values put into it are copied and must be plain
  JSON.
- Storage keeps a document as a **base** (a complete value) followed by **deltas** (operation lists). Reading
  replays deltas onto the newest base. `checkpointWhen` bounds that replay; a definition that never checkpoints grows
  without bound.
- An **address** (kind, scope, optional key) is the document's logical identity. An **incarnation** is one lifetime
  at that address. Retiring a document and creating it again gives a new incarnation at the same address.

The built-in documents are the conversation's agent (`pi.agent`), its provider session identity (`pi.provider`), the
live state (`pi.live`), the inbox (`pi.inbox`) and cost totals (`pi.usage`).

One rule applies to every transaction: **read records before the first record write.** After a transaction has
written a conversation, entry, task or submission, reading one of those throws. Document access stays available
throughout. Creation calls return what they created, so a transaction never needs to read its own writes back.

## 2.14 Observing: watches and views

| Mechanism | Delivery | For |
|---|---|---|
| **Watch** | Asynchronous. The value when attached, then one call per change carrying the new value and the operations since the last delivered value. One listener, one call at a time. | Application and UI code. |
| **Observer** | Synchronous, inside the publication of each commit, every change unfolded. Its callback may only record the change. | Adapters that must change in the same step as the Session's memory. |

A slow watch listener never slows commits. Changes that pile up while it runs are **folded** (appends to one string
join, repeated sets of one field keep the last) and delivered together. Past ten thousand pending operations it
receives one whole-value replacement. A watch is therefore a way to converge on the latest state, **not an audit
log**. Facts that must never be skipped belong in transcript entries.

Two views are built in:

- The **conversation view**: a window over the transcript (the newest 50 entries, growing to 100 before the oldest
  drop off) plus the built-in documents. A client-side helper keeps what the client has seen, shows a gap where it
  missed entries, and loads earlier pages on demand. A reconnecting client never pays for the whole transcript.
- The **task graph**: every live task, its owner link and its status, for a task panel or for debugging.

## 2.15 The storage contract

A backend has little to implement.

- **Eight kinds of write**: put a conversation, an entry, a task or a submission; and for documents, create (with a
  first base), copy (for a fork), change (a base or a delta), and retire.
- **One commit operation** that takes several *batches* in order. Each batch is one logical commit: atomic, with its
  own sequence number. The call stores a **prefix**: it stops at the first batch the backend's own checks refuse, and
  everything before that one is durable.
- **A durability receipt** per stored batch. The Session publishes a commit only after its receipt.
- **Refused versus unknown.** A refusal is a definite "no" from a check. Any other failure means the outcome is
  unknown, and the call must fail without guessing.
- **One id allocator**, always above every id ever stored, across reopens.
- **Reads**: by id, ordered scans with opaque cursors, a lookup by request id, the newest head marker at or before an
  entry, and a document's value at a point in the commit sequence.
- **Detached values.** Nothing mutable is shared across the boundary, in either direction.
- **One writer.** A storage is written by one process at a time. There is no cross-process locking.

Sending several commits in one storage call is **group commit**. It exists because throughput was otherwise limited
to one storage round trip per commit across all conversations.

| Backend | Durability note |
|---|---|
| Memory | Nothing persists. It is the reference for semantics. |
| SQLite | One transaction per call. Commits survive a process crash; the newest can be lost on power failure. |
| Append-only files (JSONL) | Records are appended, then a marker line confirms each commit. A torn tail is dropped at open. Keeps the whole history in memory. |
| IndexedDB | Browser storage. One owner at a time. |
| Cloudflare Durable Object | The object's own SQLite. |
| Chord store | The harness shares a Chord host's database (chapter 3). |

A shared **conformance suite** is the definition of "correct backend": any new backend runs the same tests.

## 2.16 The host's side of the bargain

The harness is a library. The program that embeds it (the *host*) supplies:

| The host provides | Why |
|---|---|
| A **clock** and a **timer** function | So tests can use a fake clock, and so serverless hosts can decline timers. Every process that opens one storage must use the same clock, because sleep deadlines are stored on it. |
| A reaction to **wake reports** | To decide whether a process must stay up, and when to come back. |
| An **environment** builder | To decide where tools touch files and processes. |
| **Models** and **settings** | Read at each use, never stored. |
| A **report** callback | To learn about contained failures: a faulted task, a throwing hook, a crash loop, and the one fatal storage error. |
| A **restart** on failure | The harness exposes when it closed and why; a host reopens after a storage failure. |

A harness can also be opened **read-only**, to show a session that another process drives. It recovers nothing, runs
nothing, and rejects every write.

## 2.17 Code mode, briefly

Code mode is a tool through which the model writes a script that calls the conversation's other tools. Each call is a
nested tool call, and only the script's output reaches the model. It is the one place that uses *replay*:

- The interpreter runs the script deterministically: a virtual clock, seeded randomness, a fixed time zone.
- Every result handed to the script is written to a **journal** first.
- After a restart the script runs again and receives the journaled results in the same order. It therefore makes the
  same calls, which reattach to their nested tasks by key, and then continues from where it stopped.
- If the rerun takes a different path than the journal recorded, the call ends with an error.
