# 6. Notes for a port to another language

These notes turn chapters 1 to 3 into a starting plan. They do not assume a target language. Section 6.8 is opinion;
the rest restates what upstream does or says.

## 6.1 First decision: which Pi?

There are two separate agent designs in the repository. They share the model library and a few small utility
packages, and nothing else.

| | Classic | Durable |
|---|---|---|
| Packages | `pi-agent-core` (about 2,500 lines of source) under `pi-coding-agent` (about 86,000) | `pi-durable` (about 36,000), built on a few modules of `chord` (about 71,000 in all) |
| Agent state | In memory, in one process | In storage, as commits and tasks |
| Status | The `pi` command people install | Marked experimental; used by the apps `p2` and `p3` |

These notes cover the durable design only. The shipped command's own concepts (extensions, skills, prompt templates,
themes, RPC mode) are documented under `packages/coding-agent/docs` and were not part of this study.

A port of the durable design does not need the Chord runtime. It needs the six modules listed in section 3.2, of
which only change tracking is sizeable. Port the rest of Chord only if you have Chord's problem: one application
across several processes with code reloaded while it runs.

## 6.2 The invariants to carry over

If a port keeps these, it is the same design, whatever its API looks like.

1. **One writer, one queue.** All changes to a storage go through one serial line of commits.
2. **Atomic commits.** A commit stores every one of its writes or none.
3. **Store, then show.** Nothing is observable before it is durable. The only exception is progress explicitly marked
   as cheap to lose.
4. **Effects outside commits.** A commit callback only reads and writes Session state.
5. **Publication in commit order.** Memory always shows a complete prefix of the log, plus whatever deferred progress
   it is holding.
6. **Immutable history.** Transcript entries never change. Ids are never reused and are ordered by creation.
7. **A task is a record first.** Its code can be re-entered from the last checkpoint by any process.
8. **Progress or fault.** A phase that returns without committing a different state (a new checkpoint, a wait, a
   sleep or an outcome) faults the task. Writing only a memo or a document does not count.
9. **Only a task writes its own state**; only the scheduler reserves, recovers and finalises. Anyone else can only
   mark an abort or deliver a signal.
10. **Waits can be stored states.** A phase never waits for time in memory, and tasks and tool calls can park. A few
    in-memory waits remain legal, and each holds a process for as long as it lasts.
11. **Ownership is a tree.** Abort flows down; an owner finishes only after what it owns; cleanup runs bottom-up.
12. **Names in storage, code in the program.** A task whose code is missing is blocked, never ended. (A tool call
    whose tool has gone ends with an error result instead.)
13. **Crashes are counted and bounded**; clean closes are not counted.
14. **Idempotency is the author's job, and the system says where it is needed.** Phases, hooks, gates, `cancel` and
    abort handlers can all run again, so they must be idempotent. The one thing that reruns only by declaration is a
    tool's `execute` after a crash.
15. **A storage failure is fatal to the open Session.** Recovery is always "reopen".

## 6.3 What the language has to provide

| Need | Used for |
|---|---|
| A JSON value type with deep copy and structural equality | Records, checkpoints, documents, signal values. Everything stored is JSON. |
| A serial executor | The mutation line. An actor, a single-threaded loop, or a queue behind a lock all work. |
| Concurrency outside that executor | Phases perform their effects off the line, many at once. |
| Cooperative cancellation passed explicitly | The context given to every call. |
| Transactional storage | Atomic batches. An embedded SQL database is the usual first backend. |
| An injectable clock and timer | Sleeps, backoff, deadlines, and deterministic tests. |
| Schema validation | Tool arguments, signal values, structured tool output. |
| A lookup from name and version to code | The registry of task definitions and tools. |
| A streaming model client | The generation task. Out of scope for the durable kernel itself. |

Nothing here requires serialisable coroutines, a deterministic runtime, or interception of effects. That is the
practical benefit of the explicit-state-machine style (section 1.16).

## 6.4 What is incidental

Upstream is TypeScript on Node, browsers and Cloudflare. A good deal of its text is about that platform. For each such
detail, this is the requirement behind it.

| Upstream detail | The requirement |
|---|---|
| Microtask and macrotask ordering of callbacks | A commit's observers, and the continuations of waits it resolves, run before the next commit is published. |
| Proxy-based drafts | Any way to record edits as operations and to invalidate the handle when the transaction ends. An explicit edit API does it. |
| Shared values that callers are trusted not to mutate (document and watch values are not frozen; record reads are) | Real immutable or persistent data structures, if the language has them. |
| Branded numeric id types | Distinct id types per record kind. At runtime they are plain numbers. |
| `AbortSignal` | A cancellation token. |
| Promises that resolve "once stored" | A way to await a commit's durability. |
| `setTimeout`, and declining timers on Cloudflare | An injectable timer, with a distinction between timers that resume work and timers that only free memory. |
| Durable Object alarms | Any external wake-up that outlives the process. |
| Getter-backed settings objects | Policy that is resolved at each decision, never cached or stored. |
| A QuickJS sandbox for code mode | A deterministic interpreter: virtual clock, seeded randomness. |
| The Photon image library, BM25 tool search, token budgets | Optional features. |
| Every numeric default (100 ms, 1 s, 5 restarts, 50 and 100 entries, 10,000 operations) | Tunables. |
| No savepoints (one target backend has none) | Why every batch is checked in full before it writes anything, so a refused batch leaves nothing behind. The "store a prefix" rule itself comes from each batch being an independent commit. |

## 6.5 A build order

Upstream's own examples `00` to `12` introduce the layers one at a time, and Chord's authors recorded that building
bottom-up in layers failed them (section 3.9). Both point the same way: build thin end-to-end slices, each ending in
something runnable. One possible order follows. The last column names the closest upstream example. Each covers part
of its slice, not all of it.

| # | Slice | Closest upstream example |
|---|---|---|
| 1 | The storage contract, an in-memory backend, and a test suite written against the contract, not the backend. | The upstream storage conformance suite. |
| 2 | The Session: the line, atomic commits, conversations, entries, the id allocator. | `00-conversation` (entries first appear in `01-documents`) |
| 3 | Documents, stored as whole values for now. Drafts, scopes, retirement. | `01-documents` (one conversation document; no retirement) |
| 4 | Tasks: definition, registry, reservation, phases, the step rule, outcomes, waiting for a result. | `11-tasks` |
| 5 | A persistent backend and recovery: reconciliation at open, memos, durable sleep, the injected clock. | `12-recovery` (close and reopen; the injected clock first appears in `39-ask-a-person`) |
| 6 | Ownership: child tasks, join policies, `completing`, the abort protocol and cascade. | `23-child-tasks` (`failFast` only) |
| 7 | Signals, wake reasons, the host wake report. | `38-signals`, `39-ask-a-person` |
| 8 | The agent: context derivation, submissions and the inbox, the generation and tool tasks, with a scripted fake model. | `08-context`, `13-chat`, `16-coding-tools`, `19-inbox` |
| 9 | Tool recovery: intent, replay policy, `interrupted` results, the restart limit, parks and `cancel`. | `40-tool-waits-for-webhook` (the replay-safe path only; no example shows `interrupted` or the restart limit) |
| 10 | Extensions, hooks, gates, reload and handover. | `09-registry-reload`, `30-reload-and-restart`, `44-approval-gate` (none shows a task handover) |
| 11 | Watches and views. | `04-watches`, `20-late-join`, `31-transcript` |
| 12 | Forks, subagents, nested calls, compaction. | `02-forks`, `21-subagent-foreground`, `42-parallel-children`, `24-compaction` |

**What to leave out at first.** These are optimisations or extras. Leaving them out changes what a caller sees only
at the edges (a watch would deliver whole values without operations, and a view its whole transcript):

- Group commit. Use one storage call per commit.
- Deferred commits. Store everything immediately; streaming is slower but correct.
- Base-plus-delta documents. Store whole values; add operations when a watch or a remote client needs them.
- Eviction of cached documents, windowed views, telemetry, image fitting, code mode, the extra backends.

## 6.6 Testing strategy

Durability is a property you can only trust if you test the failures.

- **A conformance suite per contract.** Upstream ships one for storage and one for the execution environment, and
  every backend runs the same tests. Write yours before the second backend.
- **Crash injection at every commit point.** For each step of the form *commit, effect, commit*: stop the process
  between the effect and the second commit, reopen, and assert that the effect did not happen twice and the task still
  finishes. Upstream's examples simulate this by abandoning one harness and opening a second on the same file.
- **Close versus crash.** Assert they differ exactly where the design says: a crash counts a restart, a close does
  not; a replay-unsafe tool is not rerun after either.
- **A fake clock.** Sleeps, backoff, deadlines and expiry are untestable otherwise.
- **A scripted fake model.** Upstream's examples use one that returns queued responses, so runs are deterministic.
- **Invariants as properties.** Ids increase; publication order equals commit order; when a task becomes terminal,
  none of its ordinary owned work is live (background work below it may be); a consumed signal key is never slept on
  again.
- **Upstream's own bug list.** The design review of the parking feature recorded the subtle bugs it found. Each is a
  ready-made regression test:
  - a sleep rejected because its key already held a value, which broke early delivery (only a consumed or expired
    key should reject a sleep; a repeated *delivery* is `duplicate` by design);
  - a signal write erased when another write replaced the whole task record in the same transaction;
  - a wake dispatched straight into the recovery-only phase, so a replay-unsafe tool could run twice;
  - wake-ups of gated calls lost across a restart;
  - a gate's deadline moving each time the gate was asked again.

## 6.7 The traps upstream warns about

Upstream's spec lists more than fifty. These are the ones most tied to durability and idempotency, in my own words.
Number 19 comes from elsewhere in the spec and the README.

1. **Work before a park can run twice.** Memoize the idempotency key before the external call.
2. **`cancel` does not run for a first run cut off before it parked.** The key is the only way back to that work.
3. **`cancel`, gates and abort handlers run again.** Make them idempotent, and memoize deadlines.
4. **`duplicate` and `closed` are final answers** to whoever sent a signal, not errors to retry.
5. **One wait per key.** A second wait of the same kind needs a new key.
6. **Signal values come from outside.** Check the sender and the meaning in the host.
7. **Nothing slow inside a commit callback.** No outside calls, no nested commits, no waiting on other work. The line
   is serial, so this can deadlock.
8. **Read records before the first record write** in a transaction.
9. **Never change a value you were handed**, such as a snapshot or a watch value. Copy it first.
10. **A watch skips intermediate states.** Facts that must not be missed go into the transcript.
11. **A document that never stores a complete value** replays an ever-longer list of operations.
12. **Stored names are a protocol.** A document kind cannot be renamed by a migration; it takes an explicit copy and
    a retirement. By the rules of sections 1.12 and 2.8, a renamed task kind leaves its live tasks blocked, and a
    renamed tool drops out of the selections that stored its old name.
13. **Keep outcomes small.** Put ids in a task's result and the data in an entry or a longer-lived document. A
    task's own documents are retired when it ends.
14. **Owned work holds its owner in `completing`.** Use background work when the owner should finish first.
15. **An abort handler cannot park or create owned work.** It compensates inline.
16. **Waiting in memory for a parked nested call holds a process.** Park on its handle instead.
17. **A host that exits when idle** must first hand the next wake-up time to something that outlives it.
18. **Loops built from hooks are not bounded by the turn limit.** A hook that asks for a fix run, which triggers the
    hook again, must bound itself.
19. **Every process that opens one storage must share one clock.** Sleep deadlines are stored on it.
20. **Retry transient storage failures inside the backend.** Above it, any storage error other than an invalid or
    cancelled read ends the Session.

## 6.8 Choices you are free to make differently

This section is opinion.

- **Use your type system where upstream uses conventions.** Task states and outcomes are tagged unions; ids are
  distinct types; "a running task has a checkpoint and a terminal one has an outcome" can be made unrepresentable to
  get wrong.
- **Prefer real immutability.** Upstream shares structures and trusts callers not to mutate them. Persistent data
  structures remove a whole class of bugs.
- **Keep the explicit phases.** It is tempting to offer "durable functions" that look like ordinary code. That needs
  deterministic replay and effect interception, and upstream confines it to one sandboxed tool.
- **Choose your own names.** Upstream is experimental and changes names between releases. Within two months of its
  first release, its changelog shows an in-phase `sleep()` removed in favour of `sleepUntil()`, `submit(tx, …)`
  becoming `admit(tx, …)`, and `subscribeCommits` becoming `observeCommits`. Port the concepts and let the names fit
  your language.
- **Decide early whether one process per session is enough.** The single-writer rule is simple and it is the reason
  much of the rest is simple. Multi-writer storage would be a different design, and upstream lists it as a non-goal.

## 6.9 Where to look upstream

Paths are relative to the repository root at commit `5c0917b`. Section numbers are steadier than line numbers.

| For | Read |
|---|---|
| The API as its users see it, with small examples | `packages/durable/README.md` |
| The authority on every rule | `packages/durable/docs/spec.md` |
| Terms and required invariants | spec §1 |
| Records, entries, context derivation | spec §2, §2.1 |
| Documents | spec §3 |
| Commits, the line, deferred commits | spec §4, §4.1, and `packages/durable/docs/group-commit.md` |
| Tasks, the effect sandwich, the scheduler, abort | spec §5.1 to §5.4 |
| Structured concurrency | spec §5.5 |
| Sleeping, wake-ups, signals | spec §5.6, §5.7 |
| Why parking and signals look the way they do, told as a story | `packages/durable/docs/suspendable/book.md` (written before the feature shipped; some shapes changed since) |
| Submissions and the inbox | spec §6 |
| Extensions, hooks, tools | spec §7.1 to §7.3 |
| The built-in tasks | spec §8.3 (generation), §8.4 (tool), §8.7 (compaction) |
| Watches and views | spec §9 |
| The storage contract and failures | spec §10, §10.1, §11 |
| The full list of traps, and the non-goals | spec §12, §13 |
| Runnable examples | `packages/durable/test/examples/` |
| The storage test suite | `packages/durable/src/testing/storage-conformance.ts` |
| Chord's rules | `packages/chord/docs/design.md` |
| Chord taught from scratch | `packages/chord/docs/tutorial/book.md` |
| Chord's build order | `packages/chord/docs/slices.md` |
| Change tracking for JSON | `packages/chord/src/delta/README.md` |
