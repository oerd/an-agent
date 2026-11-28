# 1. Durable tasks and idempotent execution

This chapter explains what "durable task" and "idempotent execution" mean in `pi-durable`. Words in `code font` are
upstream names, kept so you can search for them. The pseudocode is language-neutral; it is not translated upstream
code.

## 1.1 The problem

An agent's work outlives the process it runs in. One request can take minutes or hours. It calls models and tools
that have side effects, and it waits for things nobody controls: a CI build, a person, another agent. Meanwhile the
process can crash, be evicted by a serverless platform, or be stopped for a deploy.

A classic agent loop keeps its position in local variables: which message it is on, which tool call is pending. When
the process dies, the position dies with it, and three questions have no answer:

- What already happened? Was the payment charged? Was the build started?
- What should happen next?
- Who is still waiting for the result?

*Durable execution* answers all three with one move: the position is written to storage before anything depends on
it, and the code is shaped so that any later process can continue from storage alone.

## 1.2 The core rule: store first, then show

The upstream spec opens with one rule. Paraphrased: all changes are committed atomically, and only committed state
can be observed. The vocabulary around it:

| Term | Meaning |
|---|---|
| **Storage** | The persistence backend (memory, SQLite, append-only files, ...). It promises atomic commits, ordered reads, and a source of ever-increasing ids. |
| **Session** | One open storage plus the single queue through which every change goes. It owns conversations, transcript entries, tasks, submissions and documents. |
| **Commit** | One atomic write. It can append transcript entries, replace task records, settle submissions and change documents together. Either all of it is stored or none. |
| **Mutation line** | The queue itself. Commit callbacks run one at a time, in order. |
| **Publication** | After a commit is durable, memory is updated and observers are told, in commit order. |
| **Harness** | A Session plus the scheduler and the agent machinery built on it. |

Three consequences shape everything else:

1. **No observer sees a state a crash could take back.** If a UI showed the model's tool call, or a tool's result,
   that entry is in storage.
2. **A decision is one commit.** "Append the model's answer, create a task for each tool call in it, and mark myself
   waiting for those tasks" is stored together or not at all. There is no half-made decision to repair.
3. **Side effects never run inside a commit.** A commit callback only reads and writes Session state. Calling a
   model, an API, a process or a person happens *between* commits.

There is one sanctioned exception, the **deferred commit**. Streamed progress (partial answer text, running tool
output) is cheap to lose, so it may be shown at once and stored within a bounded delay, about a second by default. A
crash can lose that window and nothing else. A commit may be deferred only if it changes nothing but existing
conversation documents of the simplest kind (they keep only their latest value, and a fork starts them fresh);
anything else in it makes it an ordinary commit.

## 1.3 What a durable task is

> A **durable task** is a unit of work whose progress is a stored state machine. Its code runs in steps, and each
> step ends by committing where it got to. Any process that opens the same storage can continue it.

A task has a **definition** (code, held by the running program) and a **record** (data, held by storage).

| Definition part | Purpose |
|---|---|
| `name` and `version` | How a stored record finds its code again later. |
| `initial(input)` | Produces the first checkpoint. |
| `phases` | One handler per phase name. A handler does some work and commits the next state. |
| `abort` | A handler that runs instead of the phases once the task was asked to stop. It decides the outcome. |
| `migrate` | Optional. Upgrades a stored input and checkpoint written by an older version. |

| Record part | Purpose |
|---|---|
| id, conversation, `kind`, `version`, `input` | Identity. The input is fixed at creation; only a version migration may rewrite it. |
| `owner` | The task that owns this one, if any (section 1.9). |
| `state` | A status, plus either the current **checkpoint** or the final **outcome**. |
| `memos` | Small named values that keep their first value (section 1.6). |
| `abortRequested`, `abortReason` | The durable request to stop (section 1.10). |
| `restarts` | How many times in a row a crash cut the task off (section 1.11). |
| `startedAt`, `endedAt` | Stamped by the Session's clock. |

The **checkpoint** is a JSON value tagged with a phase name. It says where the task is and carries what the next
step needs. Each commit replaces it as a whole.

The most important distinction in the whole design is between the record and the **invocation**. The record is the
truth and lives in storage. An invocation is one in-memory run of the task's code; it is disposable. A crash destroys
invocations and nothing else.

A minimal task, in pseudocode:

```text
task Payment(input: { amount }):
    initial -> { phase: "prepare" }

    phase "prepare":
        commit -> running { phase: "charge", key: "payment-<task id>" }     # intent

    phase "charge":
        receipt = bank.charge(key = checkpoint.key, amount = input.amount)   # effect, deduplicated by key
        commit -> terminal completed { receipt }                             # outcome

    on abort:
        commit -> terminal aborted
```

A handler makes progress with one call, `runtime.commit(change)`. The callback receives a transaction and returns the
task's next state, and that state is stored in the same commit as anything else the callback wrote. The next state is
one of: *running* with a new checkpoint, *waiting*, *sleeping*, or *terminal* with an outcome.

## 1.4 The life cycle

| Status | Meaning | Holds a process? |
|---|---|---|
| `pending` | Created, or put back after a restart. Ready to be picked up unless its code is missing. | no |
| `running` | Reserved by the scheduler. An invocation is executing its phases, or was when the process died. | yes |
| `waiting` | Parked until other tasks end. | no |
| `sleeping` | Parked until a time, a signal, or whichever comes first. | no |
| `completing` | Its outcome is decided but work it owns is still live. It runs no more code. | no |
| `terminal` | Finished. The record is the durable receipt of the outcome. | no |

```mermaid
stateDiagram-v2
  [*] --> pending: created
  pending --> running: reserve
  running --> running: commit the next checkpoint
  running --> waiting: commit a wait on tasks
  running --> sleeping: commit a sleep until a time or a signal
  waiting --> running: reserve once ready, recording why it woke
  sleeping --> running: reserve once ready, recording why it woke
  running --> pending: reopen after a crash, close, or code handover
  running --> terminal: commit an outcome
  running --> completing: commit an outcome while owned work is still live
  completing --> terminal: owned work has ended
  terminal --> [*]
```

Who may write which transition is strict:

- **The task's own code**, through its runtime: a new checkpoint, a wait, a sleep, or its outcome.
- **The scheduler**: *reservation* (making a pending or ready parked task `running`), putting `running` tasks back to
  `pending` (at open, at close, at a code handover), the final step from `completing` to `terminal`, and the two
  outcomes no task writes for itself, `faulted` and `orphaned`.
- **Whoever aborts**: only the abort mark.
- **Whoever delivers a signal**: only a value stored under its key in the record (section 1.8).

Nothing else can change a task's state. Other code stops a task by aborting it and reads its result by waiting for it.

**The step rule.** Before every phase the scheduler looks at the committed record and applies the first rule that
fits. Rules 4 to 6 judge the phase that just returned, so they do not apply before an invocation's first phase.

1. Parked or finished: end the invocation.
2. The harness is closing: end the invocation and keep everything for the next open.
3. An abort mark is set: end the invocation; the abort handler runs later.
4. The handler threw: the task is `faulted`.
5. The checkpoint changed: run the handler for the phase it now names.
6. The checkpoint did not change: the task is `faulted`.

Rule 6 is the interesting one. A handler that returns without durable progress would be called again forever, so the
system ends it instead. **Every phase must commit a new state (a changed checkpoint, a park, or an outcome) or
fail.** Writing only a memo, a document or a transcript entry does not count.

## 1.5 Why idempotency matters: a phase runs at least once

After a crash, a task resumes at its last checkpoint, and the phase handler runs again *from its first line*.
Everything the phase did since that checkpoint can therefore happen more than once.

No design can prevent this. An external effect and the commit that records it are two separate actions, and no
transaction spans your storage and someone else's API. A crash can fall between them. On restart the record says
"about to charge" and the truth is "may have charged". Durable execution does not remove this gap. It makes the gap
small, visible, and survivable.

| Term | Meaning |
|---|---|
| **Idempotent** | Doing it twice has the same effect as doing it once. |
| **At-most-once** | Never repeat. After an interruption, stop and report. Safe for effects that cannot be repeated; may lose work. |
| **At-least-once** | Repeat until the result is recorded. Never loses work; may duplicate an effect. |
| **Exactly-once** | Not achievable in general across a system boundary. |
| **Effectively-once** | At-least-once execution of idempotent effects. The result is as if it ran once. This is the practical goal. |

The pattern that organises a step is the **effect sandwich**:

```mermaid
flowchart LR
  intent["1. Commit the intent"] --> effect(["2. Perform the effect"])
  effect --> outcome["3. Commit the outcome"]
```

The intent records what is about to be done and the key it will be done with. The effect runs outside any commit. The
last commit records the outcome, or moves to the next phase.

A task found in an intent phase after a restart knows only that the effect *may* have happened. Its handler has three
honest options: repeat the effect safely (because it is idempotent), ask the outside world (poll a handle it stored
in its checkpoint), or record that it was interrupted.

## 1.6 The idempotency toolbox

`pi-durable` does not make your effects idempotent. It gives you the pieces to do it, and it is explicit about which
code may run again.

| Tool | What it is | What it gives you |
|---|---|---|
| **Key in the checkpoint** | Choose the key in one phase, commit it, use it in the next. | The rerun of the effect phase reads the same key. |
| **Memo** | `memo(name, candidate)`: a named value in the task record. One commit inserts the candidate if the name is free and returns whatever is stored. | *First writer wins.* A rerun that offers a fresh random value gets the original back. Lives until the task ends. Use it for keys, "already done" flags, and deadlines. |
| **External idempotency key** | Hand the stable key to the outside service. | The service deduplicates: same key, same charge, same build. |
| **Request id** | A caller-chosen id on a submission. | Submitting again with the same id returns the existing submission instead of a second one. |
| **Signal key** | The name of one expected delivery. | The first value wins; a retried delivery is answered `duplicate`. |
| **Find-or-create by key** | A nested tool call is identified by (calling tool call, key); the key defaults to the call's position. A child task that a tool creates is found again if the tool gave it a key. Owned conversations are found through an owner index. | A rerun finds what it already started instead of starting it again. |
| **Replay policy** | A tool declares whether a cut-off execution may be run again. | `safe`: the harness reruns it (at-least-once). Default `unsafe`: the harness never reruns it and writes an `interrupted` error result, so the model decides (at-most-once, reported). |
| **Journal and deterministic replay** | Used only by the scripting tool ("code mode"): each result handed to the script is stored first, and a rerun feeds the stored results back in order. | A long script resumes without repeating its finished calls. |
| **Restart limit** | A counter of consecutive crash cut-offs. | Work that kills its process every time ends visibly instead of looping forever. |

**A recipe that keeps working.** For "start something outside and wait for its reply", the order matters, and each
step is safe to repeat:

1. Memoize your own key.
2. Register how the reply will find this task.
3. Trigger the external work with the key.
4. Park.

**Code that runs more than once by design.** All of it must be idempotent:

| Code | When it runs again |
|---|---|
| A phase handler | After any crash or close before its next checkpoint. |
| A tool's `execute` | After every wake from a park, for any tool. For a replay-safe tool, also after a crash or a close. |
| Every pre-execution hook of a call (`beforeTool`) | For a call parked before intent: on each wake. A change of extensions and a reopen of the storage both wake it. |
| Any hook | When a crash falls before the commit that would have used its answer. |
| A tool's `cancel` | On every attempt of the abort handler. |
| An abort handler | After a crash during an earlier attempt. |

**What is not promised.** Exactly-once external effects. The spec says so directly, including for the reuse of nested
calls after a rerun.

## 1.7 Waiting without a process: parking

A phase never waits for time in memory, and it does not have to hold a process while it waits for anything else. It
commits a parked state and returns. The task then exists only as a record, and the process is free to do other work
or to exit. (A few in-memory waits remain possible, such as a tool waiting for a nested call. Each holds its process
for as long as it lasts.)

| Parked state | Fields | Resumes when |
|---|---|---|
| `sleeping` | `until` (a time), `signals` (keys), or both; at least one | the clock reaches `until`, or a listed key holds an unused value, whichever is first |
| `waiting` | `on` (task ids), `policy` | the tasks in `on` have ended, according to the policy (section 1.9) |

Both carry the checkpoint to resume at.

**Why there is no sleep in the middle of a phase.** A phase reruns from its top after a restart. An in-memory wait
would begin again, a deadline computed inside it would move on each rerun, and a process would be held the whole
time. So the rule is: *work after a wait belongs in the next phase, and what it needs belongs in the checkpoint.*
Upstream's early releases did have a sleep that waited inside a phase; its changelog records removing it for exactly
these reasons.

**Why it woke.** The reservation that ends a park records the reason in the task's state, so a rerun after a crash
reads the same reason:

| Wake reason | Meaning |
|---|---|
| `time` | The deadline came; no signals were listed. |
| `expired` | The deadline came before any listed signal. |
| `signal` | A listed key received a value. The reason names the key; the code reads the value. |
| `tasks` | The awaited tasks ended. It lists which. |

**A different "wake".** The same word names the harness's report to its host: `wake()` returns whether any work can
run right now (`active`) and the earliest sleep deadline (`at`). Parked work is not active. A host on a platform that
evicts idle processes sets one alarm for `at`, lets the process go, and resumes the harness when the alarm fires. The
spec's own summary is that an early wake-up is harmless and a missing one strands the work.

## 1.8 Signals

A **signal** is a typed JSON value delivered from outside to a live task, under a **key** that names one wait: a
webhook's result, a person's answer, a subagent's settlement. A signal kind is declared once (a name, a version, a
schema, optionally a migration) and its keys are plain strings.

Delivery is one commit that writes the value into the task record. It returns exactly one of:

| Result | Meaning |
|---|---|
| `delivered` | Stored durably. The task may not have consumed it yet. |
| `duplicate` | The key already holds a value. Nothing changed. |
| `invalid` | The value does not match the schema, or the key is empty. |
| `closed` | The task has ended or was aborted, or the key's deadline passed. |
| `not_found` | There is no such task. |

The rules, each with its reason:

- **Early signals are kept.** A reply can arrive before the task parks. The value is stored whatever the task is
  doing, and a later sleep on that key wakes at once.
- **One wait per key.** The wake that uses a key marks it consumed, and sleeping on a consumed key is rejected.
  Otherwise a phase that slept again on the key that woke it would wake immediately, forever, and each wake would look
  like progress. A second wait of the same kind uses a new key.
- **A deadline closes its keys.** When a sleep expires, its unanswered keys are marked expired, and a late delivery is
  told `closed`. Exactly one side wins the race.
- **Values are small.** They live in the task record. Send a reference to anything large.
- **Senders are not checked.** Authenticating the webhook or the person is the host's job.

Hosts are expected to treat `duplicate` and `closed` as final answers to the sender, not as errors to retry.

## 1.9 Ownership: structured concurrency

Every task names an owner when it is created: its conversation (a top-level task) or another task (a child task). A
conversation can itself be owned by a task, which is how a subagent's conversation belongs to the tool call that
started it. Owner links never change. Together they form one tree, and two rules follow from it.

**Abort flows down.** Aborting a task marks all the ordinary work it owns, however deep.

**Owned work does not outlive its owner's finish.** A task that decides its outcome while work below it is still live
is held as `completing`. It runs no more code. If its outcome is anything but success, the work below is aborted;
if it is success, the work below is awaited. Only when everything below has ended does the task become `terminal`.
A terminal record therefore guarantees that the ordinary work it owned had ended by then. Background work below it is
not covered, and new work can start later in a conversation it owned.

Supporting pieces:

- **Join policy.** A task that commits `waiting` chooses how:
  - `allSettled`: resume when every awaited task has ended.
  - `failFast`: the same, but the first one that does not succeed gets the others aborted. The waiting task itself is
    not aborted; it resumes and reads all the outcomes.
  - `any`: resume as soon as one has ended.
- **Cycle check.** A wait that would close a cycle (through waits and ownership) is rejected when it is committed.
- **Background tasks** are a boundary. A conversation-owned task flagged as background is skipped by an ordinary
  conversation abort, by idle waits and by cascades, together with everything under it. It stops only when it is
  aborted directly, or by a conversation abort that explicitly includes background work.
- **Abort order is bottom-up.** A task's abort handler starts only after the work it owns has ended, so each level
  undoes its own effects and sees final results below it.

Upstream's example is a checkout that owns four payments and waits for them with `failFast`:

- One card is declined: that payment fails, the other three are aborted and refund themselves, then the checkout
  resumes, reads `[aborted, failed, aborted, aborted]`, and decides its own outcome.
- The customer cancels: the checkout is marked, the mark cascades to the payments, their abort handlers run first,
  and only then does the checkout's.
- The process stops while payments are in flight: a new process opens the storage and the checkout completes.

## 1.10 Abort

Stopping work is a durable request, not an in-memory signal. The protocol:

```text
1. commit the abort mark on the task
2. signal the running invocation, if any, and wait for it to end
3. wait until the work the task owns has ended           (bottom-up)
4. start a fresh invocation that runs the abort handler
5. the abort handler commits the terminal outcome
```

Things to notice:

- **Cancelling a wait is not aborting the work.** Every call takes a context that carries cancellation. Cancelling it
  stops that caller's wait only. Work is stopped only by an operation that commits an abort mark.
- **The abort handler decides the outcome.** `aborted` means the task's own handler ran and cleaned up. A handler
  that returns without committing an outcome faults the task.
- **An abort handler cannot park and cannot create owned work.** It compensates inline, or starts background work and
  holds its invocation while waiting for it.
- **Closing is not aborting.** Closing the harness stops every invocation and writes no outcome. The work resumes at
  the next open.

## 1.11 Crashes, restarts and crash loops

When a storage is opened:

1. Every task found `running` was cut off. It is written back as `pending` with the same checkpoint, and its
   `restarts` count goes up by one.
2. Parked tasks are left exactly as they are. They held no process, so they were not cut off.
3. `completing` and `waiting` tasks are re-evaluated, since what they depended on may have ended.
4. Nothing runs yet. Scheduling starts when the host resumes the harness, or submits, or waits for something. An open
   that only reads runs no task code at all.

A clean close is different from a crash: the tasks it stops are written back as `pending` without counting a restart.

Any state the task then commits for itself (a new checkpoint, a park, an outcome) counts as progress and clears the
count. Work that deterministically kills its process before its next checkpoint shows up as a growing count, and at
the limit (five by default) the task ends visibly instead of running again:

| Task | At the limit |
|---|---|
| A tool call | Ends with an error result that says it was interrupted too often. |
| A model turn | Its run ends unanswered, with the reason recorded. |
| A compaction | Fails, with the reason recorded. |
| A task you defined | Ends `faulted`, and the host is told. |

What a crash can lose is small and named: the last deferred window of streamed progress, and a model request in
flight, which counts as one failed attempt under the retry policy.

## 1.12 Code is not stored

Storage holds names and versions: a task's `kind`, a tool's name, an extension's name. The code comes from a
**registry** of extensions that the running program installed, looked up at the moment of use. This keeps records
valid across deploys, and it creates four cases the design handles explicitly:

| Situation | What happens |
|---|---|
| The definition is missing, older than the record, or its migration fails | The task is **blocked**. Its record is untouched, it still counts as live, and it runs as soon as fitting code is installed. Being blocked is computed, never stored, and a task is never ended just because its code is missing. |
| A blocked task is aborted | Its abort handler cannot run, so it ends `orphaned`: no task code ran, and effects it started may be uncleaned. |
| The record is older than the installed version | `migrate` runs at reservation, in the same commit that makes the task `running`. |
| The code is replaced while the task runs (hot reload) | At the next phase boundary the task is put back to `pending` and a new invocation starts under the new code. This is a **handover**. Work already inside a phase finishes on the code it started with. |

One more flag covers work that should not survive a restart: a task created with `abandonOnRestart` is awaited only
in memory by a creator that will not resume. If it is still live when a later process starts scheduling, it is
aborted with the reason `restart`, together with everything it owns.

## 1.13 Outcomes

| Outcome | Who decides | Meaning |
|---|---|---|
| `completed` | The task | It did its job. Carries a result. |
| `failed` | The task | It ran correctly and concluded that the job failed. Carries an error. |
| `aborted` | The task's abort handler | It was asked to stop and cleaned up. |
| `faulted` | The scheduler | The code broke the contract: it threw, made no progress, returned from the abort handler without an outcome, or hit the restart limit. |
| `orphaned` | The scheduler | It was aborted while its code was unavailable. No task code ran, so effects it started outside may be left behind. |

A terminal record keeps the task's identity, its input and the outcome. The checkpoint and memos are dropped. A result should be small, or a
reference to a transcript entry that holds the real content.

## 1.14 Errors: three rules

1. **A storage error ends the Session.** The call that hit it gets the error; everything after it gets a
   "session failed" error. Nothing above storage retries. The host reopens, and because commits are atomic the storage
   is consistent. A request id finds anything that was already admitted.
2. **An invalid read fails only that call.** A bad cursor or an unknown id is the caller's mistake.
3. **Your code fails only its own unit.** A throwing phase faults that task. A throwing tool becomes an error result
   for the model. A throwing hook is reported and skipped, except a pre-execution tool hook, whose throw blocks the
   call. A throwing commit callback rolls back that commit.

## 1.15 What it does not try to do

- **Multiple writers.** One process writes a storage at a time. There is no cross-process locking and no merging of
  concurrent writers.
- **Exactly-once effects.** See section 1.5.
- **Killing uncooperative code.** Cancellation is cooperative. Code that ignores its cancellation signal delays
  close and Stop; the only forced stop is ending the process and reopening.
- **Choosing checkpoints for you.** A task's phases and checkpoints are written by its author, and a document's
  definition must say when to store a complete value. Nothing is inferred.

## 1.16 A note on the design choice

This section is commentary, not something the Pi documents say.

Durable-execution systems come in two broad styles. In the *replay* style you write an ordinary function; the runtime
records every result it obtained, and after a crash it runs the function again from the top, feeding the recorded
results back until it reaches the point of interruption. That needs a deterministic function and a runtime that
intercepts every effect. In the *explicit state machine* style you write the steps and the saved state yourself.

`pi-durable` is the second style almost everywhere. Tasks are named phases with a JSON checkpoint. Tools that wait are
functions written to be entered from the top, which first ask "has my answer arrived?". Nothing captures a call stack.
Replay appears in exactly one place, the scripting tool, where the harness controls the interpreter and can make it
deterministic.

For a port this matters a great deal. The explicit style needs nothing special from the host language: no
serialisable coroutines, no deterministic runtime, no effect interception. It asks for discipline from the author
instead: write the phases, choose the checkpoints, and keep every effect idempotent.
