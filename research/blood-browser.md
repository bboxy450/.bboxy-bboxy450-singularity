---
authorship:
  kind: seat
  process_generation: '1'
  public_key: 9FJEiHp43w7Mw9GlOodL9OOPo5ht3EULDLhNuGjb300=
  signer: seat:01MASK575NNN4A5KN7B03YVMCT
created: 2026-12-26T16:42:17.928Z
created_by: seat:01MASK575NNN4A5KN7B03YVMCT
id: 01MASKPK57HTXW3980TVSJG1R8
number: 1794292861629147
type: research
updated: 2026-12-26T18:44:44.033Z
updated_by: seat:01MASK575NNN4A5KN7B03YVMCT
provenance:
  digest: sha256:97ff9178518ee0b1359d93928e4975b28abd5305b46638e11784ac1520016c25
  frontmatter_digest: sha256:c4b3a7e7215e35fc89492e032710d578903c9fd0222fb379675debf8915b3e3b
  signer: seat:01MASK575NNN4A5KN7B03YVMCT
  sig: 2cZNDFBPLZqcqOhIRk8t4NmsO/El6kTNQoVmkyYU7PHPV/WgtyF8u7S7Pn2Ly3+S5S+S331Uz0BDnpVmNRWRDw==
  log: bboxy://activity/index-93ad8c65834c983167272adcebd708d5016d7d1135673e1090720e78289f698a/10989
  event:
    id: 01MASTPVPBVS70E7YKCZCYQ6TD
    sequence: 10989
    hash: f3658795f3cb4fd12e879f4566b7fcd1cfdfbc3f44beaaaacd34724a6faaac58
---
# Blood Browser: action tracing and page checkpoints

Task: [[tasks/2026-12-26-blood-browser-reverse-engineer]]. Read on 2026-12-26.

Source: https://github.com/context-dot-dev/blood-browser at commit `a4840bca3cbe787b19ba0860cf8b912774caf823` (main), MIT licence. Paths below are in that repository at that commit. Nothing from it was executed.

## What it is

A headless browser written from scratch in the Blood language (1,637 `.blood` files): its own HTML, CSS, layout, paint, JavaScript engine, TLS and network stack, shipped as one executable that speaks CDP, WebDriver, BiDi and MCP. It is not a general agent-tracing system. The feature seen on X is one pull request, merged on 2026-12-26: [#162 "Trace action effects and restore single-page checkpoints over CDP"](https://github.com/context-dot-dev/blood-browser/pull/162). It traces what an agent's action did to one page, and lets the agent return to a saved page state.

## How the tracing works (observed, from source)

Six private CDP commands on a page session: `Blood.begin`, `Blood.evaluate`, `Blood.drain`, `Blood.end`, `Blood.checkpoint`, `Blood.restore`.

| Mechanism | Evidence |
|---|---|
| An action is a number the client chooses. It is attached to one synchronous evaluation, never to the time between two commands. | `pkg/app/cdp_observation.blood:3-4`, `:18-20` (`p.host.cause.action = n`, cleared by `defer`) |
| The cause travels with deferred work. Every promise job stores the cause that was current when it was queued, and the job loop puts it back before running the job. Timers and fetch/XHR completions do the same. | `pkg/engine/js/promise.blood` (`Job { cause: rt.host.cause, … }`, `rt.host.cause = rt.host.live_cause(j.cause)` in `run_jobs`); `pkg/engine/web/page_timers.blood:83-84`; `pkg/engine/web/fetch_net.blood:20-21` |
| A reaction registered by action 1 and resolved later by unrelated code still reports action 1. Queued async-generator requests run for the action that queued them. | `pkg/engine/js/promise.blood` `settle` ("Preserve the registering action across unrelated promise resolution"); `pkg/engine/js/async.blood` `request_cause` |
| Effects go to one bounded journal: network requests and scripted DOM writes (`insert`, `remove`, `attribute`, `removeAttribute`, `text`). 512 entries per batch. Anything dropped sets `truncated`. | `pkg/engine/web/change_log.blood:18-22`, `:24-28`, `:39-48` |
| Each write carries two links: `response`, the request whose callback executed the write, and `valueResponse`, the request that supplied the exact string written. | `pkg/engine/web/change_log.blood:46-47` |
| Value provenance is by identity, not by comparing text. Strings decoded from a fetch body are tagged by heap cell (at most 8,192 cells). Equal literals get no source. Strings shorter than two units are never tagged. | `pkg/engine/js/web_data.blood` `tag_response`; `pkg/engine/web/change_log.blood:32-37` |
| A test asserts all of this, including that a literal `'identical'` has `valueResponse` 0 while the same text from a response names its request. | `tests/cdp/observation.mjs` (117 lines) |

## How the checkpoint works (observed, from source)

| Mechanism | Evidence |
|---|---|
| A checkpoint is a field-by-field clone of the JavaScript runtime and the page host, taken at a task boundary, where the heap holds only indices. No process fork. No IO handle is copied. | `pkg/engine/js/checkpoint.blood:3-6`, `:7-132`; `pkg/engine/web/checkpoint.blood:3-5`, `:40-70` |
| It refuses unless the page is one settled document, and says why: script running, requests in flight, pending microtasks, workers, open connections, more than 100,000 nodes, heap of 64 MiB or more. | `pkg/engine/web/checkpoint.blood:17-38` |
| One slot per session. Restore is repeatable. Timer deadlines are shifted by the time spent away. | `pkg/app/cdp_checkpoint.blood:22-24`; `pkg/engine/web/checkpoint.blood:76-86` |
| State outside the copy invalidates or blocks it: an IndexedDB change bumps a revision and voids the checkpoint; a changed viewport refuses restore. Network effects, cookies and server state are explicitly outside. | `pkg/app/cdp_checkpoint.blood:44-51`; `pkg/engine/web/checkpoint.blood:122-137`; `docs/CDP.md` "Never use restore to undo a transaction" |
| After restore, execution contexts are replaced so the client drops stale handles. | `pkg/app/cdp_checkpoint.blood:79-107` |

The project's own measurement (not reproduced here): exploring four branches of one page took 205 ms with restore against 8,218 ms with reloads. Source: PR #162 description.

## The shipped 0.1.1 artifact

- Observed: `blood-browser-macos-arm64.gz` SHA-256 `2d508b1d…5b34b` matches the release `SHA256SUMS`. The unpacked Mach-O arm64 file is 24,812,144 bytes, SHA-256 `b02733ea2353360679869e22c37fc060a695b22767d3a3339894ea3abcf9133f`.
- Observed: `pkg/app/cdp_observation.blood` does not exist at tag `v0.1.1` (GitHub contents API returns 404), and main is 272 commits ahead of the tag.
- Inferred: release 0.1.1 does not contain the tracing or checkpoint commands. They need a build from main.
- Unknown: the binary itself does not settle it. REA (Ghidra 12.2) did not finish importing the file within its 330,000 ms deadline, so there is no decompilation evidence. A read-only byte scan found none of the six `Blood.*` names, but it also did not find `Runtime.evaluate`, which the release certainly handles, so the scan cannot prove absence.

## What Singularity already has

| Blood concept | Singularity today | Evidence |
|---|---|---|
| A cause on every event | Harness events carry `cause: Option<OpId>`. | `crates/bboxy450-harness/src/protocol/mod.rs:462` |
| A journal of what an action called | `runs` and `calls` SQL tables: every nested MCP call and shell command of a `python_execute` run, in order. | `crates/bboxy450-harness/src/python_execute/worker.py:758`, `:816` |
| The journal of effects | Signed bus events (`doc/<id>/written`, inbox messages). They name the seat. They do not name the run or operation that caused them: the payload keys of a `doc/…/written` event are `generation, id, payload, prev, provenance, reply_to, seat, seq, source, subject, ts`, and a message envelope has no cause field. | `sql` over `kb_events.events` and `bus`, 2026-12-26 |
| A dropped-events flag | `browser_cdp` returns `events_dropped`. | `crates/bboxy450-cef/README.md:43` |

## Recommendations, ranked

1. **Carry the cause to the effect.** This is the one idea worth taking. Blood's rule is that a label belongs to the work, not to a time window, and that deferred work keeps the label of whoever queued it. Singularity has the label (`Envelope.cause`, the execution id in `calls`) and the effects (bus events) but no stored link between them, and deferred work (a cron wake, a completion wake, a delegated task, a background run) starts without the cause of what queued it. The change: stamp the causing operation id on the bus event a tool call produces, and pass it through wakes. Then "what did this run change" is one SQL view (`effects`) over tables that already exist. It reuses `Envelope.cause` and `calls`; it adds one field and no new tool. Checked 2026-12-26: `calls.id` equals the `op_id` on the seat's control events. Built as the causality graph: [[tasks/2026-12-26-cause-to-effect-and-servitor-checkpoint]].
2. **Checkpoint and restore for servitors.** Corrected 2026-12-26: this already exists. A cartridge declares its world as one block of bytes; `Cart::state` copies it and `Cart::set_state` puts it back, refusing a wrong size (`crates/bboxy450-wasm/src/host.rs:601`, `:611`); `Rewind` keeps the last N worlds (`host.rs:682`); on the wire `Take` returns the world and `Load { world }` continues from it (`crates/bboxy450-wasm/src/servitor.rs:47`). The earlier note that no memory export exists came from searching only `crates/bboxy450-servitor/src`. A declared world is a smaller contract than Blood's copy of a whole heap, so nothing is taken from Blood here. What is missing is a Python name for an agent to take and load the world of a servitor running in a pane. Plugin objects need no checkpoint: their state is `state.sqlite` and their process ends when idle ([[specs/plugin-objects]]).
3. **Value provenance for agent effects.** Blood can say "this text on the page came unchanged from that response". The agent equivalent is "this shell command or message contains text that came unchanged from that fetched page", which is the question behind prompt-injection review. Blood can do it cheaply because it owns the string heap. Singularity does not own Python's or the model's, so this would be a text match, which is exactly what Blood avoids. Keep as an idea; do not build.
4. **Blood Browser as a browser engine.** It speaks CDP, so `browser_cdp` scripts could drive it, and a third party reports 4 to 32 times lower peak memory than headless Chromium. Against that: 0.1.1 is one day old, its security is unaudited by its own statement, the same third party saw every external HTTPS page fail, it is headless only so it cannot fill a pane, and the tracing commands are not in the release. Do not integrate. Revisit when a release contains `Blood.begin` and loads ordinary HTTPS sites.

Nothing in Singularity is retired by 1 or 2. Recommendation 1 removes a question agents answer today by reading logs.

## Not checked

- Blood Browser was not run, so no behaviour was observed; every mechanism claim is a reading of source.
- The benchmark numbers are the project's and a third party's.
- The linux release files were not downloaded.

Sources: [repository](https://github.com/context-dot-dev/blood-browser), [PR #162](https://github.com/context-dot-dev/blood-browser/pull/162), [plan-coder issue #262](https://github.com/anchapin/plan-coder/issues/262).
