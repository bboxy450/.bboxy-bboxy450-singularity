---
authorship:
  kind: seat
  process_generation: '2'
  public_key: wtFo7Y7rtYdYJBG6jBh+tGxu74wzW0rBhlc/03J43Tk=
  signer: seat:01MAWCSCCZ7J042GAV6TW4NM0A
created: 2026-12-28T18:31:53.511Z
created_by: seat:01MAWCSCCZ7J042GAV6TW4NM0A
id: 01MAYYRPKW7JFT58QW2MS6Y5WR
number: 1794292861629211
title: T3 Code SWOT against Singularity, and the five improvements taken from it
type: research
updated: 2026-12-28T18:31:53.511Z
updated_by: seat:01MAWCSCCZ7J042GAV6TW4NM0A
provenance:
  digest: sha256:ba9b429fcba84a72b2cfed3e9002070bc14f1b83fbe5804a7b16d2611ef6cf12
  frontmatter_digest: sha256:f99f55ba0a0c4ca34d3feda3091acbdee20bf941fd211d8c7eb79a5a845df560
  signer: seat:01MAWCSCCZ7J042GAV6TW4NM0A
  sig: UGOD+rVbcoaNXjpjg39GXiw/DzyX/WJ1bW+gSAzDjnIQ6gLkwG8JOvHmp8ec6GQz6XnO41KZ7Bh51h1TWt26Dw==
  log: bboxy://activity/index-93ad8c65834c983167272adcebd708d5016d7d1135673e1090720e78289f698a/11311
  event:
    id: 01MAYYRQ0TF1Z4NSGAJFKKT446
    sequence: 11311
    hash: ac809edafdadc5c63ebcd7b78bcfef9fcb2e4daa4652471d11266b0deb0587c8
---
# T3 Code SWOT against Singularity

Task: [[tasks/2026-12-28-nyx-t3code-swot-top5]]. Source: https://github.com/pingdotgg/t3code at `9275b5193828a01193254fc9359575d15ee2271d` (MIT, T3 Tools Inc.), cloned to `/Users/feral/mydev/research-src/t3code`. Read, never executed.

## What was read

The repository is about 1.8 million lines of TypeScript, Swift and Kotlin (`apps/server` 462k, `apps/web` 440k, `apps/mobile` 237k, `apps/mobile-nitro` 190k, `packages/client-runtime` 147k). It was not read line by line.

- Read in full or in large part: `AGENTS.md`, `README.md`, `docs/internals/01_architecture.md`, `05_remote.md`, `09_connection-runtime.md`, `11_mobile-layout.md`, `15_testing.md`, `16_performance-regressions.md`, `18_client-parity.md`, and the user docs for outside agents, devices, activity log, subagents, workflows, remote access, threads, composer and permission modes.
- Read in source: `packages/client-runtime/src/connection/supervisor.ts` (retry constants and delay, lines 55-110 and 256-273) and `connection/wakeups.ts`.
- Seen only as file and folder names: every provider package, source-control packages, `apps/desktop`, `apps/web`, the mobile feature folders.

Claims below cite the file they come from. A claim from a doc is a claim about what T3 Code says it does, not a test of it.

## What T3 Code is

A Node WebSocket server that wraps coding-agent CLIs (Claude Code, Codex, OpenCode and others, plus any ACP agent) and serves web, Electron and React Native clients (`AGENTS.md`). One thread is one agent conversation. The server owns processes, Git, checkpoints and state; clients control it over typed RPC (`docs/internals/01_architecture.md`).

## Strengths

| Strength | Evidence |
|---|---|
| One connection owner for every client. Retries have one owner, with jittered, capped backoff that a short-lived connection does not reset; phones stop redialing in the background; opening the app probes the live socket instead of trusting it. | `docs/internals/09_connection-runtime.md`; `supervisor.ts:55-110`, `:256-259` |
| Performance is gated, not hoped for: a byte budget per payload in CI, A/B benchmarks that alternate two checkouts, render counts per step. | `docs/internals/16_performance-regressions.md` |
| Live command output bypasses the event store and is streamed only while its row is expanded. | same, "Core wire invariants" |
| Event-sourced orchestration with one transaction for events, projections, receipts and an outbox; side effects run after commit in lanes, so a hung provider cannot block Stop. | `docs/internals/01_architecture.md` |
| Replay cursors carry the log's identity, so a database restored from backup answers with a snapshot instead of a wrong history. | `09_connection-runtime.md` |
| A written rule that every feature reaches every client, entry point and agent tool in the same change. | `AGENTS.md` "Hit every surface"; `docs/internals/18_client-parity.md` |
| Outside agents reach the server over MCP with OAuth, three access levels, and a lost launch reply recovered by looking up the original request id. | `docs/user/outside-agents.md` |
| Breadth: eleven agent providers, six source-control hosts, device streaming, workflows, voice. | `packages/`, `docs/user/` |
| Small conveniences that remove friction: a paste of 32 KiB or more becomes a file attachment; tool calls can be hidden; queued messages survive offline on the phone. | `docs/user/composer.md`, `activity-log.md` |

## Weaknesses

| Weakness | Evidence |
|---|---|
| Size. 1.8M lines, two mobile clients kept in step by hand (`apps/mobile` and `apps/mobile-nitro`), and a parity rule that exists because features keep missing a client. | `18_client-parity.md`: "The most common defect in this repo" |
| It wraps other vendors' CLIs. Each provider adapter tracks someone else's protocol; the head commit is a fix for one provider's approval edge case. | `git log -1`; `packages/provider-*` |
| The thread is the unit. There is no task record with an owner, a verify command and a report; delegation is a parent thread starting child threads. | `docs/user/subagents.md` |
| A hosted relay (T3 Connect) and a cloud account are the recommended remote path, with machine limits by plan. | `docs/user/remote-access.md` |
| Stack weight: Electron, React Native, Effect, a Node server. Startup and native modules need their own isolation rules. | `01_architecture.md` "Desktop process isolation" |
| Old tool output is deleted in the background by a Labs setting; features must not depend on it. | `01_architecture.md` |
| Testing policy keeps few permanent tests ("zero new tests is a valid outcome"), and there is no formal model of the connection or orchestration state. | `docs/internals/15_testing.md` |

## Opportunities for Singularity

Ranked by value to an operator today, against what Singularity already has.

| # | Opportunity | Singularity before | Taken |
|---|---|---|---|
| 1 | Backoff with jitter and a cap on the phone's redial | `link.rs` slept a fixed 3 s forever | Yes |
| 2 | No redial in the background; redial and probe when the app opens | Redialed every 3 s while suspended; a dead socket showed a stale list for up to 30 s | Yes |
| 3 | A large paste becomes an attachment | The whole paste went into the draft | Yes (desktop window) |
| 4 | A launch that is safe to repeat after a lost reply | `swarm.spawn` twice started two workers | Yes |
| 5 | One call to wait for delegated work | Each seat wrote its own polling loop | Yes (`swarm.wait`) |
| 6 | Hide successful tool calls | A closed run of tool calls is already drawn as one row (`face_rows.rs` `Folds::calls`) | No: mostly served |
| 7 | Cursor that names its log | Not checked in Singularity | No |
| 8 | A byte budget on phone-door pages as a test | The door already bounds lines (64 KiB) and items (256) in `phone_door.rs` | No: served |
| 9 | Live output only while a row is expanded | Not checked | No |
| 10 | Offline queue for phone messages | The write queue is dropped on disconnect by design (`link.rs`) | No: needs an idempotent steer first |

## Threats

- T3 Code states 500,000 users and ships on both app stores (`AGENTS.md`, `README.md`); for "drive my agents from my phone" it is the default answer. Singularity's phone app is on TestFlight for iOS only.
- It is MIT with forks encouraged, so its features spread to other tools quickly.
- Its MCP door lets any outside agent start and follow threads. That overlaps with Singularity's Python and MCP surface for agents.
- Its breadth of providers means a new agent CLI works there first.

Where Singularity differs and should stay different: one Rust UI on every platform instead of three client stacks; tasks with an owner, a verify command and a report; no hosted relay or account; formal models for stateful parts; agents reach everything through Python.

## The five improvements

1. **Phone redial backs off.** `bboxy450-term-mobile` `link.rs`: delay between half and all of a ceiling that doubles from 2 s to 60 s; a connection that lasted 30 s starts over.
2. **Phone stops in the background and checks on open.** Same file plus `mobile.rs`: no redial while suspended; opening the app redials at once, and asks a live connection one question that must be answered within 4 s.
3. **Large paste becomes an attachment.** `bboxy450-harness` `attachments.rs`, `input.rs`, `window.rs`: 32 KiB or more is one attachment; over 64 KiB it is a private file linked by path.
4. **`swarm.spawn` is safe to repeat.** `worker.py`: a task that already has an owner starts nothing and returns that seat.
5. **`swarm.wait(task_path)`.** `worker.py`: returns when the task is reported, accepted or done, or on timeout.

None of these copies T3 Code source. The ideas are common practice (jittered backoff, paste-to-attachment, idempotent launch), so no reuse credit is attached.
