---
authorship:
  kind: seat
  process_generation: '1'
  public_key: As9qLDPDFA2aNC/YM+OlHyb3pz84Jf0YelAAUU/nzsw=
  signer: seat:01MAWCSCCZ7J042GAV6TW4NM0A
created: 2026-12-27T18:45:20.845Z
created_by: seat:01MAWCSCCZ7J042GAV6TW4NM0A
id: 01MAWD4M08TYK7SSZP4VNCSBFA
number: 1794292861629196
title: 'Event-driven swarm review: wake sources, roles, graphs and gaps'
type: research
updated: 2026-12-27T18:45:20.845Z
updated_by: seat:01MAWCSCCZ7J042GAV6TW4NM0A
provenance:
  digest: sha256:54bd500a30b29686e86c5aac80f74827fcd1ba1c7ae5b2ebcb40c4d5a10df899
  frontmatter_digest: sha256:68d944d367b488aad14b89de67f625a89f71293f83890f73e299a704acfb47ca
  signer: seat:01MAWCSCCZ7J042GAV6TW4NM0A
  sig: LdzrYj923YyGJhQ6JGGSSFDapvAn364A5cRCh4ems6BlwNh/Jm0lej+eqaOuiFbxoCq+q2jSeb0kk9nOhdxeCg==
  log: bboxy://activity/index-93ad8c65834c983167272adcebd708d5016d7d1135673e1090720e78289f698a/11215
  event:
    id: 01MAWD4ME5MWYQ5PSYNS298AQ7
    sequence: 11215
    hash: 4be0cf160ceb83f8aeb59beaaa166f87a459b443de11c02c92a76a6a2fcc129a
---
# Event-driven swarm review: wake sources, roles, graphs and gaps

Question (operator, 2026-12-27): what stops Singularity from being an event-driven swarm system, where harnesses are woken by mail and outside events and say themselves how they wake; how do roles compose; what do the execution, knowledge, thinking and liveness graphs actually serve.

Method: read the source on origin/main 0028f7d18 (harness submodule pin 28c7235) and queried the live bus through `sql`. Every claim names its file and line. Claims marked *unverified* were not checked. Guidance edits belong to [[tasks/2026-12-27-vesper-event-orient]]; this record is their evidence.

## What wakes a seat today

| Source | Who declares it | Mechanism | Evidence | Limits |
|---|---|---|---|---|
| Message to the seat, a channel or a group | receiver, `attention.set/watch` | `decide()` returns wake, inbox or digest per destination and class | `crates/bbt-mux/src/messaging/attention.rs:103-137` | 128 rules (`:18`) |
| Operator message, delegated task, reply in own thread | nobody, always wakes | hard rule before any policy | `attention.rs:114-118` | cannot be turned down |
| Python run that outlives its call | the run itself | completion wake at the next idle boundary | `crates/bboxy450-harness/src/python_execute/wake.rs:39-70,110-138` | 4 active executions per seat (python_execute_orient `limits`) |
| Session store key | `watch(store, key)` | watch channel, one wake per revision | `python_execute/watch.rs:33-107` | session store only: `worker.py:678` raises on any other source; 128 watches (`watch.rs:75`) |
| Clock | `cron {schedule, prompt}` | minute loop, prompt delivered when idle, skipped if the last one is still queued | `python_execute/cron.rs:278-329` | 32 jobs (`:15`), jobs in the session's `cron.json` (`:9-10,181`), refused outside a managed harness seat (`:245-249`) |
| Mail | a run that loops `mail_wait` | blocking read of the mail CLI, at most 3600 s | `crates/bbt-mux/src/mcp/mail.rs:112-121,355-358` | a poll held by one of the 4 executions, not a wake rule |
| Plugin | operator grant `messages_to` | `host/messages.send`, one text message signed as the plugin | `crates/bbt-mux/src/plugins/host_api.rs:16-19` | text only; wakes as conversation |

All four harness-side wakes pass one gate: `Wake::admit` at an idle boundary, which drops the wake if the seat closed or its authority changed (`wake.rs:39-70`). That part is sound and already shared.

## Gaps, ranked

**G1. A bus event cannot wake a seat.** The bus carries what an event-driven seat wants: the live stream holds `doc` 8,196, `seat` 8,184, `task` 5,196, `artifact` 648 events (`sql` over `bus`, 2026-12-27). Its consumers are the GUI (`crates/bbt-mux/src/bus.rs:118-125`) and plugins (`crates/bbt-mux/src/plugins/hooks.rs:9-14`). A seat has no consumer. `attention ... kind="event"` does not reach the bus: it matches eight fixed message kinds (presence, slot claimed/released, cut claimed, landed, gate result, task transition, withdrawn; `crates/bbt-proto/src/messaging.rs:84-97`), and a seat cannot send a new one (`message_send` kinds are text, chunk, decision, withdrawn). So "wake me when this spec changes, when that task is reported, when that seat goes idle" is possible only by polling `sql` inside `watch.sample` (`worker.py:696-709`), which holds an execution open per watch. `specs/events.md` promises exactly this ("a seat ... is woken when a doc it watches changes"; `deliver: socket | wake | webhook | gui`); only `gui` and the plugin hook exist. Owner: harness `python_execute/watch.rs` plus mux `bus.rs`. Smallest fix: let `watch` take a bus subject pattern as a second source, delivered through the existing `publish_until`. No new concept: one more source for a primitive that exists.

**G2. Nothing outlives a session, so nothing can start a swarm.** Cron jobs and watches live in the session (`cron.rs:9-10`, `watch.rs:7`); a wake needs a live managed seat (`cron.rs:245-249`, `watch.rs:63-68`). When the seat closes its reactions die, and no event can spawn a seat. An event-driven swarm needs one durable reactor that receives an event and calls `seat_spawn` and `task_delegate`. The servitor (worker kit) is the concept already chosen for "keeps working after its maker leaves". *Unverified:* whether a servitor can call seat tools today.

**G3. No outside-event door.** `specs/events.md` specifies `ext/<source>/<kind>` ingress (GitHub, CI, webhook, cron). The live bus has zero `ext` subjects and the source has no ingress (`rg 'ingress|webhook'` over `crates/bbt-mux/src` finds only the wormhole comment and skill text). `ext` exists only as an empty message folder (`messaging/service.rs:1058-1064`, `tree.rs:146`). What works now: a plugin publishes `plugin/<candidate>/<subject>` (`host_api.rs:13-15`), which no seat can be woken by (G1), or sends a text message (wakes). Once G1 lands, a plugin event is wakeable and a webhook receiver is one small plugin or servitor, not a new subsystem.

**G4. No fan-out primitive.** One worker costs `workspace_prepare`, `workspace_get` until ready, `seat_spawn`, `task_delegate` (workflow text at `crates/bbt-mux/src/mcp/workspaces.rs:323`). `swarm` in Python has only `audit` and `banish` (`worker.py:1597-1714`). `seat_spawn` launches "a seat in a new tab" and its schema has no headless option, so every worker is a GUI tab. Smallest fix: `swarm.spawn(task_paths, profile)` as a Python program over the four tools, the way `banish` is one over the close-out tools. *Unverified:* per-seat memory and token cost; no measurement taken.

**G5. "How do I wake" has four homes.** Attention rules are in the mux (`orient.attention`); cron, watches and pending completion wakes are in the harness and appear only under `reactive` in `python_execute_orient`. No single call lists everything that will wake this seat. Fix: `attention.get()` in Python also returns cron jobs, watches and armed runs. A view, no new state.

**G6. Mail is a poll, not a rule.** See the table. `mail_install_swarm` installs a "receptionist and routing rules" (`mail.rs:228-238`); it runs an external executable (`machines.rs:275`) and was *not read*. If the receptionist already routes mail into seat messages, mail wakes are solved by attention rules and only need saying in orient.

**G7. Two solo seats, one operator message, no claim.** Both solo seats received the same request and each wrote a task for all of it; the split was made by DM. Nothing in the task system lets a broadcast request be claimed once.

## Roles

Roles are data: `RoleCatalog::builtin` lists oracle, architect, creativity, researcher, executor, qa, shell, solo and sudo (`crates/bbt-proto/src/gui/roles.rs:85-113`), cached from operator settings (`crates/bbt-mux/src/logic/role_catalog.rs:26-60`). Authority has two values only, class Oracle or Worker. The class gates tools (`mcp/tools.rs:24-35,187,268`; 25 checks in `messaging/service.rs`, 13 in `mcp/work_items.rs`). The role name changes three things: the prompt, attention defaults (architect and creativity get conversation as inbox, other Oracle-class wake, workers digest; `attention.rs:38-52`), and sudo.

| Layer | Class | Adds | Evidence |
|---|---|---|---|
| sudo | Oracle | every swarm, spawn anywhere, message as the operator, `sudo_as` any live seat; never nests | `mcp/sudo.rs:7-13,266` |
| oracle, architect | Oracle | spawn, delegate, accept, write protected records, execution graph, account scope | `mcp/tools.rs:26-35` |
| solo | Oracle | same grants as oracle; the prompt makes the operator's request its task and forbids spawning unless asked | `roles.rs:93` |
| executor, creativity, researcher, qa, shell | Worker | own tasks and documents only | `mcp/tools.rs:187,243` |

Composition is therefore a strict stack: sudo over swarms, an Oracle-class seat over one swarm, workers under a task. Solo is "an oracle told not to delegate": the code would let it run a swarm, only the prompt stops it. For event-driven swarms that is the cheap lever: a solo seat asked by the operator to fan out already has every grant.

Every role's default for events is inbox (`attention.rs:50`). That is the right cost default, and it means no seat is event-driven until it says so.

## Graphs

| Operator's name | What serves it | Evidence | Missing |
|---|---|---|---|
| execution | `graph_read {graph: execution}`, Oracle class | `mcp/tools.rs:261-318` | nodes are documents and the seat's own id; my seat's read returned 0 nodes and 0 edges (`orient.execution`, 2026-12-27). Runs, turns and tool calls are not in it; they are in `sql` tables `runs`, `calls`, `turns` |
| knowledge | `graph_read` `task` and `markdown`; `provenance_*` | `mcp/tools.rs:233-245`; index also holds Artifact and Provenance graphs (`crates/bbt-mux/src/index.rs:375-381`) | artifact and provenance graphs are not readable through `graph_read` |
| thinking | none | 24,920 `reasoning` rows in `sql` table `items`; `rg thinking` finds no graph | no projection links reasoning to the task or decision it produced |
| liveness | none as a graph | seat adapter state and grade in `seat_get`/`orient`; `swarm.audit()` findings (`worker.py:1631`) | no edges (who waits on whom, which wake is armed for which seat). `crates/bboxy450-term/src/stall.rs` is frame timing, not seat liveness |

The operator names four graphs; the code names three, and two of the four have no graph. Cheapest honest step: orient says which tool answers each of the four words. A liveness graph (seats, their armed wakes, the tasks they wait on) falls out of G5 almost for free and is the one worth building, because an event-driven swarm is asleep most of the time and "asleep" must be told apart from "dead".

## ACP

The harness is an ACP server (`crates/bboxy450-harness/src/frontends/acp.rs:7`) and an ACP client that drives any ACP agent as a seat (`backend/acp_agent.rs:8-21`), selected by a profile with `provider: acp-agent` and `agent.command` (`provider/profile.rs:41-65,149-159`). This seat runs that way (`orient.seat.adapter.detail`: `acp:claude-agent-acp`), and the operator's second message reached it mid-turn. Tapping existing inference through ACP exists. *Unverified:* cron, watch and completion wakes on an ACP-agent seat; none fired in this session.

## Order of work

1. G1: bus subject as a `watch` source. Unlocks doc, task, seat and plugin events as wakes.
2. G5: one view of everything that wakes a seat, which is also the liveness graph's data.
3. G4: `swarm.spawn` as a Python program.
4. G2: a durable reactor as a servitor, after checking what a servitor may call.
5. G3: a webhook plugin, which needs only G1.
6. Guidance (Vesper's task): orient teaches the table above, the four graph words, and that events are inbox until watched.

## Not checked

Mail receptionist internals, wormhole ingress (`crates/bbt-mux/src/wormhole/mod.rs:7`), remote machines, cost per seat, `specs/nodes.den`, `specs/messaging-transport-plugins.den`, and whether an outside process may message a seat through `ctl` without the operator's device.
