# 4. Worked example: a tool call that waits for a webhook

> Upstream source: `packages/durable/test/examples/40-tool-waits-for-webhook.ts` (210 lines), at commit `5c0917b`.
> This chapter is written from a reading of that file and of the spec sections it exercises. Nothing upstream was
> executed, so the "what the script shows" notes are derived from the code, not captured from a run.

This is the one example to study if you only study one. In a single script it shows a durable task surviving a crash,
an idempotency key doing its job, a wait that holds no process, a retried delivery being absorbed, and cleanup on Stop.
Chapter 1 defines the terms used here.

## The problem

A user asks the agent to "run CI on main". The model calls a tool, `run_ci`. The CI service takes twenty minutes and
reports back by calling a webhook. Four things must hold:

1. **Nothing runs while waiting.** No process is kept alive for twenty minutes just to hold a pending call.
2. **A crash starts no second build.** If the process dies after the build was triggered, the next process must find
   the same build, not start another.
3. **Retries are harmless.** CI services retry webhooks. The second delivery must change nothing.
4. **Stop cleans up.** If the user stops the agent while the build runs, the build is cancelled.

An in-memory agent loop can do none of these: the pending call lives in a variable, and the variable dies with the
process.

## The cast

| Piece | What it is in the example |
|---|---|
| CI service | A fake that keeps builds **by idempotency key**: triggering twice with the same key returns the same build. It can cancel by build id or by key. |
| Webhook registry | A fake table in the host: "when the callback for *X* arrives, deliver it as signal key *K* to task *T*". In a real host this table must itself be durable, and registering twice must be harmless. |
| Signal kind | `example.ci-result`, version 1, with a schema: a status (`passed` or `failed`) and a log URL. |
| Tool | `run_ci`, declared **replay-safe**, with two entry points: `execute` and `cancel`. |
| Model | A scripted fake provider that answers, in order: a call to `run_ci` for `main`; the text "CI is green."; a call to `run_ci` for `feature`. |
| Storage | One SQLite file in a temporary directory. Two harnesses open it one after the other to stand for two processes. |
| Host wake callback | The harness is opened with `onWake`, which tells it not to arm its own timer for sleeps. The host decides when a process is needed. |

## The tool, in language-neutral pseudocode

This is a paraphrase of the logic, not the upstream code.

```text
execute(args, api):
    state = api.read_signal(CiResult, key = "done")

    if state is a value:                       # the webhook has arrived
        return result("CI <status>: <logUrl>", is_error = (status != passed))
    if state is "expired":                     # the deadline came first
        return error_result("CI build never reported")

    # Nothing has arrived. Either a fresh call, or a rerun after a crash that happened before the park was stored.
    run_id = api.memo("ci.run", candidate = new_random_id())      # first writer wins
    webhooks.expect(run_id -> signal "done" of task api.task_id)  # register BEFORE triggering
    build  = ci.trigger(ref = args.ref, idempotency_key = run_id)
    api.details({ build_id: build.id })                           # shown by UIs

    return PARK sleep(
        signals    = [CiResult.key("done")],
        until      = api.now() + 2 hours,
        checkpoint = { build_id: build.id })

cancel(args, api):
    if api.checkpoint exists:   ci.cancel(api.checkpoint.build_id)       # stopped while parked
    else:                       ci.cancel_by_key(api.memo("ci.run"))     # safety net: no park checkpoint to read
```

Two things about its shape matter more than any line in it:

- **It is written to be entered from the top, any number of times.** There is no saved call stack and no "resume
  here". The first thing it does is ask "has my answer already arrived?". The same function body serves the first
  call, a rerun after a crash, and the run after a wake.
- **It never waits.** It returns either a result or a *park*: a description of what it is waiting for. The harness
  stores that description and ends the in-memory run.

## The script in four acts

"Committed" below means "stored atomically, and only then visible to anyone".

### Act 1: a crash after the side effect, before the park

| # | What happens | What storage holds afterwards |
|---|---|---|
| 1 | The host opens harness 1 and submits the input "Run CI on main". | One commit: the submission (placed), the user's transcript entry, the run marker in the live document, and a pending **generation task**. |
| 2 | The generation task prepares the prompt, calls the model, and gets back an assistant message containing a tool call. | One commit: the assistant entry, a pending **tool task** owned by the generation, a status slot for the call, and the generation's own state set to *waiting* on that tool task. |
| 3 | The tool task starts in its `call` phase: resolve the tool by name, validate the arguments, run any pre-execution hooks. Then it commits **intent**. | The tool task's checkpoint is now `execute`, holding the final arguments and the replay policy `safe`. From here on, "the effect may have happened". |
| 4 | `execute` runs: no signal yet; it memoizes a random run id; registers the webhook expectation; triggers the build; publishes the build id as details. | The memo `ci.run = A` is in the task record. The outside world has **build-1**. |
| 5 | The process "dies" here. The example simulates it by never letting `execute` return and abandoning harness 1. | The tool task is still recorded as *running* at checkpoint `execute`. No park was stored. |

The script then shows the CI service's builds: there is one.

### Act 2: a new process reruns the call and finds the same build

| # | What happens | What storage holds afterwards |
|---|---|---|
| 6 | Harness 2 opens the same database. Opening reconciles: every task found *running* was cut off, so it is written back as *pending* and its consecutive-restart count goes up by one. | Tool task: *pending*, checkpoint `execute`, restarts 1. The generation was *waiting*, so it is untouched and uncounted. |
| 7 | Scheduling starts. The tool task is reserved again. Because its checkpoint is `execute`, this is the recovery path. The stored policy and the tool's current declaration are both `safe`, so `execute` runs again with the **stored** arguments. Pre-execution hooks are not asked again. | Tool task: *running*. |
| 8 | `execute` from the top: still no signal. It offers a *new* random id to the memo and gets **A** back, because the first writer won. It registers the same expectation again, and triggers CI with key A. The CI service recognises the key and returns build-1. | Nothing new outside: still one build. |
| 9 | `execute` returns the park. One commit stores it. | Tool task: *sleeping* on signal key `example.ci-result/done`, deadline in two hours, checkpoint `parked` with the build id. The slot shows `sleeping`. The in-memory run has ended. |

The script shows the builds again (still one), the parked slot, and the harness's wake report: nothing is runnable now,
and the next moment a process is needed is the two-hour deadline. A serverless host could let the process go at this
point and set one alarm.

### Act 3: the webhook arrives, twice

| # | What happens | What storage holds afterwards |
|---|---|---|
| 10 | CI calls the host's webhook. The host looks up its registry and delivers the payload as a signal to the task. The result is `delivered`. | The value is validated against the signal's schema and stored in the task record under its key. |
| 11 | CI retries the webhook. The host delivers again. The result is `duplicate`. | Unchanged: the key already holds a value. |
| 12 | The scheduler sees a sleeping task with an unused value under a key it listed. The reservation commit makes it *running*, records **why it woke** (a signal, and which key), and marks the key *consumed*. | Tool task: *running*, with a wake reason. |
| 13 | The `parked` phase commits intent again (this time including the wake reason and the park's checkpoint), then runs `execute` from the top with the same arguments. It reads the signal, finds the value, and returns a normal result. | One commit: the tool-result transcript entry, the slot marked done, the tool task terminal with outcome *completed*. |
| 14 | The generation's wait is satisfied. It ends the tool round and hands the run to a successor generation task, which calls the model with the tool result in context. The model answers "CI is green.". | The answer entry is committed, the submission settles as *done*, and the run marker is removed. The conversation is idle. |

The script shows the two delivery results and the text of the tool result. Steps 11 and 12 can happen in either
order; the retry is answered `duplicate` either way, because a consumed key still holds its value.

### Act 4: Stop while parked

| # | What happens | What storage holds afterwards |
|---|---|---|
| 15 | A second input, "Run CI on feature". The model calls `run_ci` again. This is a new tool task with its own memos, so it gets a new run id, starts **build-2**, and parks. | A second sleeping tool task, owned by a waiting generation. |
| 16 | The host aborts the conversation (what a Stop button does). An **abort mark** is committed on the conversation's live work. | Both tasks are marked. No code has run yet. |
| 17 | Abort runs bottom-up. The tool task has nothing below it, so its abort handler runs first. Because the call was parked, the handler runs the tool's `cancel`, which reads the park's checkpoint and cancels build-2. Then it commits an *aborted* error result for the call. | Tool task terminal, outcome *aborted*. Build-2 is cancelled outside. |
| 18 | Now the generation's abort handler runs. It ends the run and settles the input as unanswered, with reason `aborted`. The abort call returns once the conversation is idle. | Generation terminal. The live document records why the run ended without an answer. |

The script shows the builds (build-1 untouched, build-2 cancelled) and the aborted tool result.

## The tool task's life, as one picture

```mermaid
stateDiagram-v2
  [*] --> call
  call --> execute: 1. commit intent
  execute --> execute: 2. process dies, reopen, run again
  execute --> parked: 3. returns a park
  parked --> execute: 4. signal delivered
  execute --> terminal: 5. returns a result
  terminal --> [*]
```

The states are the tool task's checkpoints, and the numbers give the order of events in the script:

1. Intent is committed before the side effect happens.
2. On reopen the task goes from *running* to *pending* with one restart counted. Both the stored and the current
   policy say `safe`, so `execute` runs again, and the same memo gives the same key and the same build.
3. The task is now *sleeping* on the signal key `ci-result/done`, with a deadline in two hours. Nothing runs, and the
   process may exit.
4. The reservation records the wake reason and consumes the key. The new intent includes the wake.
5. `execute` reads the signal and returns a result. The task is *completed*, and the result entry is in the
   transcript.

## What each step teaches

| Step | Concept (chapter 1 or 2) |
|---|---|
| 1 | **Durable admission.** An input is a stored record before anything acts on it. |
| 2 | **One commit for a decision.** The model's answer, the task it spawns and the wait are stored together or not at all. |
| 3 | **Intent before effect.** The first half of the effect sandwich. |
| 4, 8 | **Memo as a stable idempotency key.** First writer wins, so a rerun's fresh candidate loses. The external system deduplicates by that key. |
| 6 | **Reconciliation at open**, and the restart counter that guards against crash loops. |
| 7 | **Replay policy.** The harness reruns code after a crash only where the author declared a rerun safe. |
| 9 | **Parking.** A wait is a stored state, not a suspended function. Nothing is held in memory. |
| 10, 11 | **Signals.** The first value for a key wins; a retry is told `duplicate`. |
| 12, 13 | **Wake reasons** and **one wait per key**. The code is re-entered from the top and told why. |
| 16–18 | **Structured abort.** A durable mark, cleanup from the leaves up, and a `cancel` that may run more than once. |

## What if...

- **...the tool were not declared replay-safe?** At step 7 the harness would not run it again. It would write an
  `interrupted` error result for the call, built from whatever partial output had been stored, and the model would
  read that and decide what to do. Build-1 would keep running in CI with nothing tracking it. The harness treats an
  unknown side effect as "ask the model", never as "try again and hope".
- **...the crash came before the memo was stored?** Nothing external had happened yet. The rerun starts clean with a
  new key.
- **...the webhook arrived before the park was stored?** The value is stored on the task anyway (an *early signal*).
  When the sleep on that key is committed, it wakes at once.
- **...no webhook arrived for two hours?** At the first scheduling pass after the deadline (in this script's setup,
  when the host's own alarm resumes the harness), the task wakes with reason `expired` and the key is closed. The
  tool reads "expired" and returns an error result. A webhook that arrives later is told `closed`.
- **...the process is gone when the webhook arrives?** Delivering a signal needs an open harness. The host starts a
  process, opens the storage, and then delivers. Nothing is lost by the delay, because the wait is in storage.
- **...the process restarts while the call is parked?** No tool code runs at all. A sleeping task is not "cut off", so
  it is not counted as a restart either.
- **...the user presses Stop during the first run, before any park is stored?** There are two cases. If `execute`
  still returns its park, the abort mark makes the harness refuse to store it, and the harness calls `cancel` once, in
  that run, with the park's checkpoint. The build is cancelled by id. If the run is cut off before that (by a crash,
  say), no `cancel` runs at all for a first run. The memoized key is then the only handle on the build, and whoever
  cleans up has to use it. By the spec's rules `cancel` always has a park's checkpoint to read when it runs for this
  tool, so the by-key branch in the example's `cancel` is a safety net, not a path this script takes.

## The same idea in ninety lines

`12-recovery.ts` is the smallest version of the same lesson, with no model and no tool. It defines a `Ticker` task
with one phase that counts to five:

1. Each pass checks a memo named after the current tick. If the memo is absent, it stores it and then prints the tick.
2. It then either finishes with a result, or commits a short durable sleep whose checkpoint names the next tick.
3. The script closes the harness right after tick 2 was printed, before the next checkpoint was stored, which is the
   same situation as a crash between an effect and the commit that records it.
4. A second harness opens the file without scheduling anything and reads the stored record: the checkpoint still says
   tick 2, and the memos show which ticks were printed.
5. A third harness waits for the task. Waiting starts scheduling; tick 2's phase runs again, sees its memo, and does
   not print twice. The count completes.

A phase reruns from the top, and a memo prevents the duplicate effect. Everything in example 40 is this, plus a
model, a durable wait and the outside world. (For a sleeping task that actually crosses a restart, see the third
scenario of `23-child-tasks.ts`.)

## Other examples worth reading

All are in `packages/durable/test/examples/`.

| File | Why read it |
|---|---|
| `11-tasks.ts` | The minimal task: a two-phase payment that stores a key, then charges with it. |
| `23-child-tasks.ts` | Structured concurrency: a checkout owns four payments and waits for them. One card is declined (the others are aborted and refund themselves); the customer cancels (children clean up before the parent); the process stops mid-way and a new one finishes. |
| `38-signals.ts`, `39-ask-a-person.ts` | Every signal delivery result, and a task that sleeps on a person's answer with a deadline. |
| `41-tool-polls.ts` | Parking on time instead of a signal: polling a slow job with backoff. |
| `42-parallel-children.ts` | A tool that starts several nested calls without waiting, parks until any finishes, and collects results by key across wakes. |
| `21-subagent-foreground.ts`, `43-subagent-waits.ts` | A subagent as a child conversation owned by the tool call; then the same, parked on the child's settlement. |
| `44-approval-gate.ts` | A hook that parks a call *before* it runs, until a person approves it. |
| `19-inbox.ts`, `33-turn-limit-and-continue.ts` | What happens to input that arrives while the agent is busy, and how a failed run is continued. |
| `00` to `10` | The layers underneath, one at a time: conversations, documents, forks, watches, the harness, configuration, reload, extension state. |
