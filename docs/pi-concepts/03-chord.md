# 3. Chord: the object runtime underneath

The package is spelled `chord` (`@earendil-works/chord`). It is larger than `pi-durable` (about 71,000 lines of
TypeScript against 36,000), and most of it is not about durability at all. This chapter separates the small part a port
of the durable harness needs from the large part it can ignore, and explains the vocabulary of both.

## 3.1 What Chord is, and why Pi has it

Chord is a runtime for one application spread over several processes. The processes are called *hosts* and form a
tree: one server, worker processes started on demand, and clients such as browser tabs and terminals. Application
code arrives as *plugins*. A plugin declares which *object types* it serves; the runtime creates the objects. Nobody
touches an object directly. A consumer holds a *reference*, which gives it a live copy of the object's state, callable
methods, and events, and which works the same on one host or across several.

Two goals drive the design:

- **Reload.** A plugin's code can be replaced inside the running application. Hosts keep running, and data,
  connections and running work survive where they can.
- **Errors look like disconnects.** State resynchronises by itself after any failure. The runtime never retries a
  call on your behalf.

Pi has it because of its newer apps. `apps/p2` is a prototype: a self-hosted server with a web page and a terminal
client, built from Chord plugins. `apps/p3` is its successor: a Pi server on your machine with one worker process per
session, which has no page yet. In both, Chord carries the application, and `pi-durable` runs inside it as the part
that must survive crashes.

## 3.2 The part of Chord that the durable harness needs

`pi-durable` imports six standalone modules from Chord. Five are small; change tracking (`delta`, about 4,000 lines)
is most of the work. A port of the harness needs equivalents of these and nothing else. (Its only other imports from Chord are two optional bridges, covered in section 3.8: a storage backend
on Chord's store, and an adapter that reads a Chord registry.)

| Module | What it provides |
|---|---|
| `context` | An immutable value passed explicitly to every asynchronous call, after the required arguments. It carries a cancellation signal, the current telemetry span, and typed values. There is no ambient "current context"; you derive a child to add cancellation or a span. |
| `json` | The JSON value type, a deep copy, and a validity check. "Strict" JSON: plain objects, dense arrays, finite numbers. |
| `delta` | Change tracking for a JSON value (below). |
| `watch` | The watch interface described in section 2.14, with its two call kinds (a value, or a failure the source may recover from) and its end reasons. |
| `output` | A bounded window over an output stream (keep the head or the tail, count what was dropped) and paced progress commits. |
| `sqlite` | A minimal portable database interface with atomic schema migrations. |

### Delta: tracking changes to a JSON value

Delta is what turns "edit this document" into a compact list of operations that storage can append and a remote copy
can apply.

```text
tracker.value ─▶ begin change ─▶ edit the draft ─▶ prepare ─▶ adopt
                                                      │           │
                                 (base, new value, operations)    swaps the tracker's value; nothing else changes it
```

- A **tracker** is the authority for one JSON value. It always holds the latest adopted revision.
- A **draft** is an editable overlay on a revision, usable only while its change is open.
- **Prepare** produces the candidate: the base it started from, the new value, and the exact operations between them.
  Preparing changes nothing.
- **Adopt** validates the candidate against the tracker's current revision and swaps one pointer. It is the only
  change of authority.
- A **replica** is anything that reaches the same value by applying the same operation batches in order.
- Revisions are treated as immutable and share unchanged subtrees. Upstream relies on convention here and does not
  freeze values.

The operation vocabulary is small:

| Code | Meaning |
|---|---|
| `r` | Replace the whole value. |
| `s` | Set an object property or array element. |
| `d` | Delete a property or remove an element. |
| `a` | Append text to a string. |
| `t` | Drop characters from the front of a string. |
| `p` | Splice an array. |
| `m` | Reorder an array by a permutation. |

The string operations exist for streamed text: a growing answer is a series of appends, and a sliding output window
is appends at the back plus drops at the front.

**Folding** merges batches that are waiting for a slow consumer: appends to one string join, a later set of a simple
value on the same path replaces the earlier one, and a whole-value replacement discards everything before it.
Structural edits, such as an array splice, stop the merging. Beyond a bound, the queue
becomes a single "replace with the current value". This one mechanism serves watches, links to other hosts, and
deferred commits.

## 3.3 The model in ten terms

```text
   client (browser tab) ──┐
   client (terminal)  ────┤ links
                          ▼
                       server ──route──▶ worker  (one per address, for example one per session)
                                         worker  ...
```

1. **Host.** One participant: a process, a tab, a terminal. A *server* and its *workers* have addresses; *clients*
   do not, so nothing routes to them.
2. **Link.** An ordered two-way message channel between two hosts.
3. **Principal.** The application's typed answer to "who is calling". Links stamp it; callers cannot forge it.
4. **Object type**, also called a **contract**. A runtime value: a name, a version, *params* that select the
   instance, and *members* (state, methods, events). A `local` type is usable only on its own host. A `remote` type
   is reachable across links, and the principal is part of its identity, so each principal gets its own object.
5. **Facet and plugin.** A plugin is a named, independently reloadable unit of code. Its *facet* for one kind of host
   is a list of declarations: the types it serves and what it contributes to registries.
6. **Object, factory, attempt.** There is one object per identity. Its *factory* is a synchronous function with no
   effects that declares the object's parts and returns its members. One activation of an object on one version of
   its code is an *attempt*.
7. **Reference.** The only handle to an object. It keeps the object alive, exposes state, methods and events, has a
   status (loading, live, failed, ended), and survives dropped links and reloads.
8. **Document, transaction, line.** A *document* is a named JSON value an object owns. Changes happen in a
   *transaction*. Each object has a *line*: a queue that runs its transactions one at a time.
9. **Store.** The host's one transactional database: documents, tables, a single commit queue, and a commit sequence
   number.
10. **Registry.** An extension point. Plugins *contribute* values, and the registry's owner composes them into one.

## 3.4 More vocabulary, by area

**Topology**

| Term | Meaning |
|---|---|
| Incarnation | A fresh id for each start of a host, so a restarted worker can be told from its predecessor. |
| Host kind, address | A named family of addressable hosts with parameters, and one member of it ("the worker for session X"). |
| Route | A host's rule for reaching hosts of a kind. It may start the worker on first use. |
| Relay | A host that forwards requests it cannot serve, without reading their contents. |
| Revocation | Ending every object and link of a principal at once. |

**Objects**

| Term | Meaning |
|---|---|
| Host-lifetime object | A local type with empty params. Started with the host and never reference-counted. The only place persisted data may live. |
| Admission | A per-caller decision made before the factory runs: allow (with granted members) or deny (with a reason). A changed decision rebuilds that caller's object. |
| Grantable member | A member a caller has only if its admission granted it. |
| Dependency, parked | What a factory declares it needs. An attempt waits, without a timeout, until all are live. |
| Seal | Closing an attempt: its handles refuse new work and its late commits are rejected. |
| Failure cause | `transient` (retry with backoff), `broken` (needs a reload or an explicit retry), `waiting` (not its fault; woken by an event), `denied`. |
| Native | An outside resource (a socket, a file watcher) opened when the object goes live and closed when it ends. |

**State and reactions**

| Term | Meaning |
|---|---|
| Watchable | A JSON value that can be watched: each change arrives as the new value plus operations. |
| Derive | A pure function over watchables, recomputed when they change, and only while something consumes it. |
| Routine | An object's standing behaviour. One kind reacts to every value of a source; the other runs once when the object goes live, for loops and timers. Not persisted. Written as an idempotent reconciler. |
| Table, live query | Rows owned by an object, and a bounded query over them that stays current as commits land. |
| Outbox, archive | An ordered log of the store's writes for copying elsewhere, and a complete export of a store. |
| Event | A fire-and-forget member. Delivered at most once; never stored or replayed. |

**Work**

| Term | Meaning |
|---|---|
| Job | Owned work that a call starts and that outlives the call (section 3.7). |
| Root scope | A call scope for code outside objects, with a principal and cancellation. |
| Old work | Calls that were running when a plugin was reloaded, and whatever they cause. They finish on the old code. |

## 3.5 Rules worth keeping

Each of these is a design decision with a reason, and each transfers to any language.

1. **Factories only declare; the runtime activates.** Because a factory has no effects, it can be run in a rehearsal
   against new code before a reload commits.
2. **Single ownership.** Every piece of data has one owner, and no transaction spans two owners. A rule that involves
   two owners is restored by the dependent one's idempotent routine reading the other's state, because a "notify" call
   can be lost.
3. **Persisted data lives only in host-lifetime objects.** A per-caller object's identity includes the caller, so data
   stored under it would be orphaned when the caller changes.
4. **Identity comes from the link, never from arguments.** Arguments can be forged.
5. **Arguments are checked at the provider, for every caller.** Results and state are not checked.
6. **A reference ends only when its holder ends it**, never because the provider restarted or was reloaded.
7. **No retries and no request ids in the runtime.** A call in flight when a link drops fails and is not sent again.
   Deduplication belongs to the application, with its own keys.
8. **One commit reaches each consumer as one unit.** Derived values recompute once per commit, and each link gets one
   message per commit.
9. **A slow consumer gets coarser updates, never stale or unbounded ones.** This is folding again.
10. **A call's answer is sent after the state committed before it.** A caller that gets "done" already has the state
    that "done" refers to.
11. **Inside a transaction, only transaction operations.** No I/O, no other objects, no nested transactions.
12. **An unknown storage outcome stops the store.** A definite refusal fails only that commit.
13. **Reload is explicit, staged, and switched atomically.** Calls already running finish on the old code.
14. **Events are at-most-once.** Anything that must not be lost is state, not an event.

Rule 7 is worth comparing with chapter 1. Chord's calls are deliberately *at-most-once*. Work that must survive is
expressed as state plus a reconciling routine, as a job, or as a durable task.

## 3.6 How the main mechanisms work

**Activating an object.** The first request for an identity starts an attempt:

1. Admission, if the type has one.
2. The factory runs and declares the parts.
3. Persisted documents load and tables are prepared.
4. The attempt parks until its dependencies are live.
5. The members the factory returned are checked against the contract.
6. Natives open in declaration order, derived values are computed, and the object is live. Routines start.

Upstream's documents differ on the order of the last two steps; this is the order in the source. Calls that arrive
earlier queue until step 6. Ending reverses the order: new calls are rejected, running handlers
drain under a cancelled context, natives close in reverse, references are released last.

**Calls and state across a link.** A consumer sends a *hold* naming a type, a version, params and an address. The
answer is a snapshot of the state. After that, every commit on the provider sends one *state* message with the
operations of that commit, and the consumer applies it and acknowledges. Calls name their hold and a method and get a
result or an error. After a dropped link, every hold is established again and gets a fresh snapshot.

**Flow control.** At most a small fixed number of state messages may be unacknowledged per consumer. Beyond that the
provider folds the waiting operations, and the next acknowledgement releases one message carrying the net change. The
stream paces itself to the link, with no byte accounting. Calls have a separate window; calls over the limit wait at
the caller.

**Reload.** The new plugin set is *staged* first: each affected object's new factory runs in a rehearsal. A plugin
that fails staging keeps its old code. Then one atomic switch publishes the new code, and each object of a changed or
removed plugin gets a *fate*:

| Object was | Fate |
|---|---|
| Of a type that was removed | **Ended.** Its holders wait. |
| Failed, parked or still activating | **Retried** on the new code. |
| Live | **Restarted.** The old attempt keeps serving old work until it drains or a time bound passes, then it is sealed. The successor activates on the same documents. New calls wait meanwhile. |
| Restarted or retried, but its new attempt has to wait for a dependency | **Parked.** Reported with the cause; it activates once the dependency is there. |

Rolling the change out host by host (server, then workers, then clients) is the application's job. A contract change
that crosses hosts leaves a gap inside one rollout: a consumer rolled out before its provider waits until the
provider's turn. The way to avoid the gap is two rollouts: first the provider serving the new version while still
accepting the old, then the consumers.

**The store's commit step.** Commits from every owner on a host go through one short, serialised step: check the
writer is not sealed, begin, write, commit, then switch the owner's memory to the committed value (*adoption*) inside
the same step, then notify. Memory never shows commit N without N−1. Commits waiting behind a running step share one
backend transaction, each with its own sequence number.

## 3.7 Jobs, and how they differ from durable tasks

A **job** is Chord's answer to "work that a call starts and that outlives the call". It has three parts, which
upstream describes as borrowing the durable sandwich:

- **Intent.** One transaction on the owning object's line validates the arguments, returns the existing run if one
  with the same **key** is unsettled (deduplication), refuses if the concurrency limit is reached, and otherwise
  writes a run record and a per-run state document.
- **Run.** One function that performs the effects, outside any transaction. It gets a cancellation signal, the job id
  (the base for idempotency keys it hands to outside services), and a handle for progress commits.
- **Finish.** One transaction that records the application's result and deletes the run record together.

A job can be **persisted**, and then it must choose what a restart does: `rerun` (run again from the top, so `run`
must be idempotent) or `abandon` (finish with an aborted outcome). Restarts are counted and cleared by progress, and
five in a row end the run, exactly as for tasks.

| | Chord job | Durable task |
|---|---|---|
| Owned by | One Chord object. | A conversation or another task, in an ownership tree. |
| Shape | Fixed: intent, one opaque `run`, finish. | Explicit phases; the checkpoint is replaced at each step. |
| After a crash | Only a persisted job survives. With `rerun`, `run` starts again from the top; with `abandon`, the job goes to `finish` with an aborted outcome. An in-memory run is lost. | Resumes at the last checkpoint. |
| Waiting | Holds a process for its whole life. | Parks with no process: sleeps, waits, signals. |
| Stopping | A cancellation signal, stored for persisted jobs. No abort handler: `run` decides. If it stops, `finish` sees an aborted outcome; a result it still returns stands. | A durable mark, then the task's own abort handler decides the outcome. |
| Concurrency | A per-job limit, a deduplication key, chaining from `finish`. | Join policies, cascading bottom-up abort, the `completing` hold. |
| Code changes | Mappings from older versions, or "blocked: version". | `migrate`, blocked on missing code, handover. |

Chord's own design draws the line the same way: a job is one opaque `run` between an intent and a finish, owned by
an object. Multi-step work with sleeps, waits or an ownership tree is a durable task.

## 3.8 How the durable harness sits on Chord

- **Shared modules.** The six modules of section 3.2, so both have one context type and one JSON type.
- **Shared database.** A storage backend (`StoreStorage`) puts the harness's records in the Chord host's store. The
  harness and the application's objects then share one commit queue, one sequence, one id allocator and one export.
- **Views as sources.** A Chord object can *follow* a durable view (a conversation, the task graph, a document)
  through the harness's synchronous observers, and re-expose it as its own state to browsers and terminals.
- **Publication in one step.** Following two views of one durable commit through two asynchronous watches would let
  a derived value see a combination that never existed (upstream calls it a *tear*). So a durable commit is always
  published as one synchronous unit. When the harness runs on the host's store, that unit runs inside the host's
  batch, and derived values recompute once.
- **The harness as an object.** In the apps, the harness is a host-lifetime object opened during startup. Plugins
  contribute durable extensions through a Chord registry, and the composed value is the harness's registry.
- **Where data goes.** Application state lives in Chord documents. Only what is bound to the transcript lives in the
  durable harness.

Durable's own examples `35-durable-on-the-store.ts`, `36-durable-views.ts` and `37-harness-registry.ts` show these
three connections.

## 3.9 Where to start reading

- **`docs/design.md`** is the rule book: upstream calls it the one current statement of every rule. `docs/slices.md`
  (the build plan) is also kept current, and `docs/decisions.md` is the complete decision log. The per-slice
  specifications and the design books are history.
- **`docs/tutorial/book.md`** builds one application, a shared household to-do list with a server, a worker per
  list, a web page and a terminal client. It introduces principals first, then contracts and addresses, tables and
  live queries, admission, HTTP routes, the page, reload, and telemetry.
- **`test/examples/`** has about 75 numbered examples, one topic each. A short path through them:

| Example | Topic |
|---|---|
| `01-objects.ts` | A contract, a facet, a reference, a call, and reference-counted lifetime on one host. |
| `02-documents.ts`, `21-persisted-documents.ts` | In-memory documents and atomic transactions; then the same state surviving a restart on a SQLite-backed store. |
| `08-remote.ts`, `10-drops.ts` | Two hosts over one link; references surviving a lost link. |
| `18-routines.ts` | Standing reactions. |
| `19-jobs.ts`, `28-persisted-jobs.ts` | Jobs, and jobs that survive a crash. |
| `33-reload.ts`, `64-old-work.ts` | Reload fates; old calls finishing on old code. |

`19-jobs.ts` is the one closest to this document's subject. A server object runs a fake shell command as a job. The
example starts it twice with the same key and gets the same run back, shows an owner seeing the output while a guest
sees each run's id, phase and command but no output, shows a second start being refused while one runs, and shows an abort that keeps the output
flushed so far and still reaches `finish`.

- **`docs/slices.md`** records the order Chord itself was built in, and why. The authors first built bottom-up, layer
  by layer, and found that each layer guessed at needs that did not exist yet; that code was deleted. They then built
  *slices*: the thinnest end-to-end path through every layer a feature needs. In outline, the order was: one host
  with local objects; failures and natives; remote objects over one link; surviving drops; links and relays; routines
  and jobs; the store; durable on the store; registries; the dependency model; reload; plugins; HTTP and workers; the
  app kit; web and terminal clients; telemetry. That list is a ready-made plan for anyone reimplementing it.

## 3.10 Reading Chord's documents with care

Chord's `docs/` directory keeps its history, and several documents describe designs that were later replaced.

- `docs/layer-2.md` describes code that was discarded. Only its decisions section still holds.
- The store and observers design books predate later changes to table addressing and to the storage signature.
- Defaults differ between documents. The call window, for instance, has one value in the older flow-control book and
  another in `design.md`. Treat every number as a tunable.
- `design.md` itself is not uniform about the wire protocol's version number, and marks a few features as not built
  or undecided.

When two documents disagree, `design.md` wins, and for anything about the durable harness the durable spec wins.
