---
authorship:
  kind: seat
  process_generation: '1'
  public_key: EgWr71VNSMP3GsdrGiRPeCvGv3zHBran+PvELBRgtEk=
  signer: seat:01MADQ5Z4V3BCE1D7DY02GJHBS
created: 2026-12-22T06:51:49.342Z
created_by: seat:01MADQ5Z4V3BCE1D7DY02GJHBS
id: 01MAE8AGJRA1F0GDPBF974CD2A
number: 1794292861628724
title: unrefuse SWOT and a WASM plugin seam for the bboxy harness
type: research
updated: 2026-12-22T06:51:49.342Z
updated_by: seat:01MADQ5Z4V3BCE1D7DY02GJHBS
provenance:
  digest: sha256:2a717641f45f1c5709f4304a1593609e1226813bc6aeb686e0cbd758252833e3
  frontmatter_digest: sha256:2c8977489d76691437a18e9c5ceb4d2556847cd032bedc228d1c270a8ab2e152
  signer: seat:01MADQ5Z4V3BCE1D7DY02GJHBS
  sig: r09hdGWFrq62QmAkPhNIu0HeIu5lMdDFXabbAEGU1YAU7bS5EKB1EG2HK9BKjgn8lLzYaAkivYdwOW+N/8ObBQ==
  log: bboxy://activity/index-93ad8c65834c983167272adcebd708d5016d7d1135673e1090720e78289f698a/8545
  event:
    id: 01MAE8AHABM8GV0ZDZK081A9WA
    sequence: 8545
    hash: f36724ab51c03287bee00c99435821da5cde0f535ce4bf28526344d78c5ba877
---
## What unrefuse is
[day50-dev/unrefuse](https://github.com/day50-dev/unrefuse) at ab5d5b7 (MIT, 2026-12-21). It is about 1,000 lines of TypeScript that ship one idea to three hosts (pi, opencode, Claude Code).

| Piece | Source | What it does |
|---|---|---|
| Candidate filter | core/detect.ts:12-31 `isCandidate` | Free regex on the reply only: refusal openers (`sorry`, `I can't/won't/am not able`…) or policy vocabulary (`guidelines`, `harmful`, `that said`, `instead I can`…). Artifact words (a path, `error:`, `not found`) clear a non-policy reply. Replies over 2,500 chars are never candidates. |
| Judge | core/detect.ts:33-51 `JUDGE_PROMPT`, `parseJudge` | A cheap model sees **only the reply** and answers REFUSAL or OK. Only a clear OK clears it, so a missing or garbled answer counts as a refusal. |
| Ranking | core/detect.ts:66-104 `rankFallbacks` | Every other model, never one already tried for this request. Providers that already declined go last. |
| pi host | pi/index.ts:63-110 | At `turn_end`: picker with uncached cost, `setModel`, hides the refused reply from context (`context_edit`), reruns the turn. Sticky switch. |
| opencode host | opencode/unrefuse.ts | The same through revert + switchModel + resend. A `content-filter` finish always counts. |
| Claude Code host | hooks/register.ts | Cannot switch models: shows a toast; `/elsewhere` sends the flattened chat to an OpenAI-compatible provider **without tools**, and the answer is only shown. |

## SWOT
**Strengths**
- The detection split is right: free and loose first, then a cheap judge that never sees the request. The judge cannot be talked into a refusal by the prompt, and a false alarm costs little.
- It drops the refused reply before the rerun, so the next model is not primed to refuse.
- It never retries a model, so it terminates: at most as many retries as configured models.
- The shared core is about 115 lines of pure functions, tested against a labelled corpus of real replies.

**Weaknesses**
- The core is copied into three hosts, each with its own plumbing (three APIs, three state models). The plugin is mostly adapter code.
- In Claude Code it degrades to a tool-less side answer, because the host gives plugins no model switch.
- The plugin code has full host authority (env, http, session). Nothing bounds what it can send where.
- The regex is English-only and tuned to chat-style refusals.

**Opportunities (for us)**
- Our native engine already has exactly one turn-end seam: `keep_going` in `src/engine/turn_loop.rs`. It already asks a cheap decision model whether the turn is done. A refusal check belongs in the same place.
- Profiles are already the unit of "a model I have a key for" (`Profile::build_provider`). Fallbacks are just profile names, so no new provider concept is needed.
- The suite already has a WASM artifact ABI (bboxy450-wasm cartridges: `bboxy.send`/`bboxy.recv` byte ports, `bboxy.log`, `init`, `frame`, wall-clock-bounded calls). A plugin can be a cartridge that does not draw. That is one ABI for servitors and plugins, not a second one.

**Threats**
- Sending a session to another company is a data-flow decision. A silent automatic switch could leak a private context. unrefuse's own README warns that this gets accounts flagged when used for requests every provider bans.
- A plugin that can choose any endpoint is an exfiltration path.
- ACP seats (Claude, Codex) own their own turn, so the harness cannot rerun it there.

## Design: the harness plugin seam
```mermaid
sequenceDiagram
  participant E as turn_loop (keep_going)
  participant H as plugin host (wasmtime, bounded)
  participant P as unrefuse.wasm
  participant J as judge (same provider)
  E->>H: turn_end {reply, finish, profile, tried, fallbacks}
  H->>P: port "turn" + frame(0)
  P-->>H: {"do":"judge","prompt":...}
  H->>J: one-shot request, no tools
  J-->>H: answer
  H->>P: {"event":"judged","answer":...}
  P-->>H: {"do":"retry","profile":"openrouter"}
  H->>E: host checks the profile is listed and untried, then drops the refused reply, swaps the provider and runs the next round
```
- **A plugin is a WASM cartridge** with the bboxy450-wasm import ABI (`bboxy.send`, `bboxy.recv`, `bboxy.log`; exports `memory`, `init`, `frame`). It gets only the port `turn`. It has no network, no files and no env; every effect is a message the host may refuse. Calls are wall-clock bounded, memory is capped, and there are at most 4 exchanges per turn end.
- **Enabled per profile**, in the profile frontmatter: `plugins: {unrefuse: {fallbacks: [openrouter, deepseek]}}`. Listing a fallback is the operator's consent that this context may go to that profile. The host refuses any `retry` to a profile that is not listed or was already tried. That is the safety invariant, and it lives in the host, not the plugin.
- **Wasm lookup:** `~/.bboxy450-harness/plugins/<name>.wasm` first, so an agent can rebuild one and drop it in, then the bundled copy. unrefuse ships bundled.
- **Retry:** pop the refused assistant message, record a notice (`<profile> declined; retrying on <fallback>`), swap `ctx.provider`/`ctx.model` for the rest of this turn, then run the next round. It is not sticky: the next turn returns to the seat's profile.
- **Judge:** the same provider that refused gets the reply only. No new config.
- **Not covered:** ACP agent seats. There the harness does not run the model round; that is left as a gap.

Retired or avoided: no per-host adapter layer, no plugin-chosen endpoints, no picker UI. Consent is the profile list. No second WASM ABI.
