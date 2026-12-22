# Models, swarms and council

Read this when you are choosing a model, delegating work, deciding whether a swarm is justified, convening a council, or checking whether an external model is in service.

Back to [SKILL.md](../SKILL.md).

## Roster and effort

Claude roles run at **Medium** effort. The two external scouts, Sol and Helium, run at **low** effort. Fast mode is off everywhere.

| Role | Model | Harness | T3 provider and model id |
|---|---|---|---|
| Orchestrator and PR reviewer | Claude Opus 5.5 | Claude Code | `claudeAgent` / `claude-opus-5-5` |
| Implementation, fixes (rounds 1-5), research, docs | Claude Haiku 5.5 | Claude Code | `claudeAgent` / `claude-haiku-5-5` |
| Fix rounds 6 and later, diagnosis | Claude Sonnet 5.5 | Claude Code | `claudeAgent` / `claude-sonnet-5-5` |

Set effort explicitly in `target.options`: medium for the Claude roles, low for Sol and Helium. Claude Fable is not used for swarm work.

## Out of service, and when it returns

After 2026-12-30 the external models (Sol and Helium) stop unless the owner renews them; the security-file stop stays in the loop.

Owner decision 2026-12-18 made the build and review loop Claude-only. The owner changed the trial on 2026-12-22: Sol 6.2 runs at low effort from 2026-12-22 (read-only, security and code bugs). The Sol trial ends 2026-12-30 unless the owner renews it. After that the Sol gate ends with it, and the security-file stop stays in the loop.

| Model | Former seat | Status | Returns |
|---|---|---|---|
| Codex GPT-6.2 Sol | PR review, complex escalation; security and code bugs | Trial since 2026-12-22, low effort, read-only; feedback only, except the sensitive-PR Sol gate; budget applies | Trial ends 2026-12-30 unless the owner renews it |
| Codex GPT-6.2 Astra | Council, OpenAI seat | Not active | Only if the owner says so |
| Antigravity Gemini 4 Hydrogen | Council, Google seat | Not active; never an implementer | Only if the owner says so; feedback only |
| Antigravity Gemini Helium (`gemini-helium`) | Performance and code-health scout | Read-only, low effort; one area at a time; never holds a merge | Ask the owner first until Antigravity usage resets; after that, at most 2 checks a week, until 2026-12-30 unless the owner renews it |

Gemini Hydrogen is the only Gemini council seat name. Helium is a scout, not a council seat. (History: the former Gemini 4 Neon council seat is retired; do not use that name.)

During the Sol trial (2026-12-22 to 2026-12-30), Sol gives feedback after the work is done. It never sits in the build loop. Apart from the sensitive-PR Sol gate ([review-and-merge.md](review-and-merge.md#sol-gate-on-sensitive-prs)), where only a coordinator-confirmed serious finding holds a merge, external models never block a merge. Builds use the orchestrator's own family (Claude).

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
- Seats: Claude Opus 5.5 (`claudeAgent` / `claude-opus-5-5`) for the Anthropic perspective, and Claude Sonnet 5.5 (`claudeAgent` / `claude-sonnet-5-5`) for requirements alignment, feasibility and maintainability. Sol may join as a feedback seat while its trial runs.
- GPT Astra and Gemini Hydrogen are not active. They return only if the owner says so.
- ValKhana runs the council at medium effort. This overrides the vendored `council` skill, which asks for high reasoning effort. This is the only place this override is stated; other files link here.
- Load the bare `council` skill through the harness. Do not use a plugin variant.
- A model must not sit on a council that judges work it implemented. Report the conflict and ask the owner.

## External usage budget

- Sol: about 12-15 sessions a week, throttled by the weekly percentage shown in the Codex logs.
- Sol: low effort during the trial, read-only.
- Helium: ask the owner first until Antigravity usage resets; after that, at most 2 checks a week, until 2026-12-30 unless the owner renews it. Stop at the first quota error. T3 cannot show Antigravity quota.
- Spread external usage across the week. Rotate PR sweeps by what changed.
