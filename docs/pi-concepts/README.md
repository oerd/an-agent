# Pi's durable runtime: concept notes

Notes on the concepts and terminology of two packages in the Pi agent repository, `durable` and `chord`, written as
the starting point for re-implementing the ideas in another language.

| | |
|---|---|
| Upstream | `github.com/earendil-works/pi` (the older `badlogic/pi-mono` address redirects to it) |
| Commit read | `5c0917b7a9c3a2ecc0fb3e8c75f98cb4f72bef35`, dated 2026-11-27. The main branch advanced to `ccda1f7` while these notes were written; none of the newer commits touch the two packages. |
| Packages | `packages/durable` is `@earendil-works/pi-durable` 1.6.1. `packages/chord` is `@earendil-works/chord` 1.6.1. |
| Licence | MIT, © 2026 Earendil Inc. |

## The two packages in one paragraph each

**`pi-durable`** is an agent harness in which state is stored before it is shown. (The one exception is streamed
progress, which is shown at once and stored within about a second.) Conversations, model turns, tool calls and
application state are committed atomically to storage. Work is expressed as *durable tasks*: stored state
machines that any later process can continue. If the process dies mid-turn, opening the storage again picks the work
up where it stopped.

**`chord`** is an object runtime for an application spread over several processes (a server, workers, browser tabs,
terminals) whose plugins can be reloaded while it runs. The durable harness uses a few small modules from it, and can
optionally share its database.

## Where they sit in Pi

```mermaid
flowchart TB
  subgraph shipped["Shipped today"]
    pi["pi<br/>the command"]
    core["pi-agent-core<br/>in-memory loop"]
    pi --> core
  end
  subgraph newer["Experimental, newer"]
    apps["apps p2 and p3"]
    durable["pi-durable<br/>durable harness"]
    chord["chord<br/>object runtime"]
    env["pi-env<br/>remote tools"]
    apps --> durable
    apps --> chord
    apps --> env
    durable --> chord
  end
  ai["pi-ai<br/>model providers"]
  core --> ai
  durable --> ai
```

An arrow means "is built on". `p2` is a prototype and `p3` its successor. Chapters 1, 2 and 4 cover `pi-durable`;
chapter 3 covers `chord`. Small utility packages are left out of the picture: `pi-schema` and `pi-telemetry` on both
sides, and `pi-tui`, `pi-codemode` and `pi-mcp` under the `pi` command and the `p2` app.

The `pi` command that people install today does not use `pi-durable` or `chord`. `pi-durable` is marked experimental
upstream. Chord's README carries no such mark, but its changelog lists breaking changes in almost every release, and
its design document calls its API names working names.

## Chapters

| | Chapter | Read it for |
|---|---|---|
| 1 | [Durable tasks and idempotent execution](01-durable-execution.md) | What a durable task is, why code runs at least once, how idempotency is achieved, parking, signals, ownership, abort, recovery. **Start here.** |
| 2 | [The agent built on durable tasks](02-agent-harness.md) | How a tool-calling agent is made from those pieces: transcript, submissions, runs, tools, hooks, documents, storage. Reference material. |
| 3 | [Chord](03-chord.md) | What Chord is, the small part the harness needs, its vocabulary, and how its jobs differ from durable tasks. |
| 4 | [Worked example](04-worked-example-ci-webhook.md) | One upstream example followed step by step: a tool call that survives a crash, waits for a webhook without a process, and is cancelled. **Read second.** |
| 5 | [Glossary](05-glossary.md) | Every term, one or two lines each. |
| 6 | [Notes for a port](06-porting-notes.md) | What to keep, what is incidental to JavaScript, a build order, a testing strategy, and upstream's own warnings. |

## The short version

1. **Store first, then show.** Every change is an atomic commit, stored before anyone can observe it. Streamed
   progress is the one exception.
2. **A durable task is a stored state machine.** Named phases; a JSON checkpoint replaced at each step; the record in
   storage is the truth and the running code is disposable.
3. **A phase runs at least once.** After a crash it starts again from its first line, so every effect in it must be
   safe to repeat.
4. **Idempotency is built from small pieces**: commit the intent first, keep a stable key in a first-writer-wins memo,
   hand that key to the outside service, and let request ids and signal keys absorb retries.
5. **A tool call cut off by a crash is rerun only if the tool declared that safe.** Otherwise the harness reports the
   interruption to the model.
6. **Waiting is a stored state.** A task that waits for a time, a signal, or other tasks holds no process.
7. **Work forms an ownership tree.** Stopping flows down; finishing waits for what is owned; cleanup runs from the
   leaves up.
8. **Storage holds names, the program holds code.** Missing code blocks a task; it never destroys it.
9. **Crashes are counted.** Work that kills its process every time ends visibly instead of looping.
10. **The Chord runtime is optional for a port.** The harness needs six standalone modules from it, and only change
    tracking is sizeable.

## How these notes were made

- **Read, not run.** Nothing from the upstream repository was executed. Where chapter 4 says what a script shows, that
  is derived from reading it.
- **Sources.** The package READMEs; the durable specification (`packages/durable/docs/spec.md`, about 7,300 lines,
  which upstream calls normative); upstream's design books for parking and for group commit; Chord's design, tutorial,
  store and jobs documents; and the examples of both packages.
- **Division of reading.** The durable README, the core of the specification (terms, commits, tasks, submissions,
  the tool task, the storage interface) and the examples described here were read directly. The remaining
  specification sections and the Chord documents were read by eight parallel reader agents, and their notes were
  merged. The claims these chapters lean on most were then checked against the source, and the one place where two
  readers disagreed was resolved.
- **Fact-check.** Three independent checkers then compared every chapter with the upstream documents and source.
  They confirmed the core account, including each step of the worked example, and found a few real errors and a
  number of imprecise statements. All of their corrections are applied.
- **Own words.** The chapters describe behaviour and reasons. Upstream identifiers are kept in `code font` so each
  term can be looked up. The pseudocode is language-neutral and is not translated upstream code.
- **Limits.** This compresses more than 20,000 lines of design documents. Edge cases are simplified. When a detail
  matters, the upstream specification is the authority, and section 6.9 says where to look. Not read: Chord's
  decision log, its benchmarks, its dependency-model book, and most of its per-slice specifications.

## On "clean room"

Pi is MIT-licensed. Copying or translating its code is permitted as long as the copyright notice and the licence text
go with it, so a strict clean-room process is a choice here and not a legal necessity. (That is a description of the
licence, not legal advice.)

If you want the separation anyway, the usual arrangement has two roles. One reads the original and writes
specifications. The other implements from the specifications and never opens the original. These notes are written
for that hand-off.

The more practical reason to work from concepts is the one in section 6.4: a good part of upstream's text is about
JavaScript's event loop and about Cloudflare, and translating that line by line would import problems the target
language does not have.
