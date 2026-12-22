# Models, swarms and council

Read this when you are choosing a model, delegating work, deciding whether a swarm is justified, convening a council, or checking whether an external model is in service.

Back to [SKILL.md](../SKILL.md).

## Roster and effort

All roles run at **Medium** effort. Fast mode is off everywhere.

| Role | Model | Harness | T3 provider and model id |
|---|---|---|---|
| Orchestrator and PR reviewer | Claude Opus 5.5 | Claude Code | `claudeAgent` / `claude-opus-5-5` |
| Implementation, fixes (rounds 1-5), research, docs | Claude Haiku 5.5 | Claude Code | `claudeAgent` / `claude-haiku-5-5` |
| Fix rounds 6 and later, diagnosis | Claude Sonnet 5.5 | Claude Code | `claudeAgent` / `claude-sonnet-5-5` |

Set effort explicitly to medium in `target.options`. Claude Fable is not used for swarm work.

## Out of service, and when it returns

Owner decision 2026-12-18: Claude-only for everything, including reviews and council, until the external-models trial week starts on 2026-12-23 (after the Codex usage reset at 13:18 local). The trial week is confirmed by the owner (2026-12-19) and runs from 2026-12-23 to 2026-12-30. After 2026-12-30 the external models stop unless the owner renews them.

| Model | Former seat | Status | Returns |
|---|---|---|---|
| Codex GPT-6.2 Sol | PR review, complex escalation | Out (usage limit) | Trial week 2026-12-23 to 2026-12-30 (confirmed); feedback only, except the Sol gate on sensitive PRs |
| Codex GPT-6.2 Astra | Council, OpenAI seat | Out | Trial week 2026-12-23 to 2026-12-30 (confirmed); feedback only |
| Antigravity Gemini 4 Hydrogen | Council, Google seat | Out; removed as an implementer | Trial week 2026-12-23 to 2026-12-30 (confirmed); feedback only; never an implementer |

Gemini Hydrogen is the only Gemini seat name. (History: the former Gemini 4 Neon council seat is retired; do not use that name.)

During the trial week (2026-12-23 to 2026-12-30), these models give feedback after the work is done. They never sit in the build loop. Apart from the Sol gate on sensitive PRs ([review-and-merge.md](review-and-merge.md#sol-gate-on-sensitive-prs)), they never block a merge. Builds use the orchestrator's own family (Claude).

## Delegation rules

- The orchestrator owns requirements, planning, synthesis and final verification. It delegates implementation rather than doing it.
- Call `orchestrator_capabilities` once per thread before the first delegation. Provider instance ids differ by environment; confirm them there.
- Use `delegate_task`, with `isolation:"worktree"` for parallel or PR-bound work.
- Do not duplicate work across models unless independent verification is genuinely needed.
- If a requested provider or model is unavailable, report it. Do not substitute silently.

## Swarms and capacity

- Plan first, then swarm. Swarm only planned, independent, PR-sized tasks. Never swarm debugging, design or infrastructure work.
- 1 swarm per thread.
- Haiku-heavy. Never Fable.
- Evidence: all five Claude 5-hour limit hits (2026-12-16 to 12-18) came with 3-8 concurrent workflows. One swarm uses about 3% of a window.
- No fixed agent-count roles or personas (no "security engineer", no "frontend optimizer"). Use general reviewers.
- Throughput comes from the merge lane. See [review-and-merge.md](review-and-merge.md#merge-lane).

### Concurrency on Main

- Agents on Main run in one memory-capped group with no swap.
- At most 2 working agents (implementing or reviewing) at once.
- Single-worker test runs; run typecheck separately from tests.

## AI Council

Council is for real decisions and milestones, not routine work. It never substitutes for PR review.

- Brief: 5 KB or less. No repository browsing; the brief carries what the council needs.
- No fixed-interval council (no six-hourly council).
- Seats while Claude-only (until the trial week starts on 2026-12-23): Claude Opus 5.5 (`claudeAgent` / `claude-opus-5-5`) for the Anthropic perspective, and Claude Sonnet 5.5 (`claudeAgent` / `claude-sonnet-5-5`) for requirements alignment, feasibility and maintainability.
- From 2026-12-23 to 2026-12-30 (the trial week), GPT Astra and Gemini Hydrogen seats return as feedback seats. After 2026-12-30 the external models stop unless the owner renews them.
- ValKhana runs the council at medium effort. This overrides the vendored `council` skill, which asks for high reasoning effort. This is the only place this override is stated; other files link here.
- Load the bare `council` skill through the harness. Do not use a plugin variant.
- A model must not sit on a council that judges work it implemented. Report the conflict and ask the owner.

## External usage budget

- Sol: about 12-15 sessions a week, throttled by the weekly percentage shown in the Codex logs.
- Gemini Hydrogen: a fixed allowance. Stop at the first quota error. T3 cannot show Antigravity quota.
- Spread external usage across the week. Rotate PR sweeps by what changed.
