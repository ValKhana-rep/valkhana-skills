# Models, swarms and council

Read this when you are choosing a model, delegating work, deciding whether a swarm is justified, convening a council, or checking whether an external model is in service.

Back to [SKILL.md](../SKILL.md).

## Roster and effort

Claude roles run at **Medium** effort. The two external scouts, Sol and Helium, run at **low** effort. Fast mode is off everywhere.

| Role | Model | Harness | T3 provider and model id |
|---|---|---|---|
| Orchestrator and PR reviewer | Claude Opus 5.6 | Claude Code | `claudeAgent` / `claude-opus-5-6` |
| Implementation, fixes (rounds 1-5), research, docs | Claude Haiku 5.5 | Claude Code | `claudeAgent` / `claude-haiku-5-5` |
| Fix rounds 6 and later, diagnosis | Claude Sonnet 5.6 | Claude Code | `claudeAgent` / `claude-sonnet-5-6` |

Set effort explicitly in `target.options`: medium for the Claude roles, low for Sol and Helium. Claude Fable is not used for swarm work.

## Out of service, and when it returns

Sol 6.2 is permanent (owner decision 2026-12-22). Helium ends on 2026-12-30 (owner decision 2026-12-23). It returns only if the owner says so.

Owner decision 2026-12-18 made the build and review loop Claude-only. Since 2026-12-22 Sol reviews sensitive PRs for security and code bugs, read-only and at low effort. The Sol gate and the security-file stop have no end date.

| Model | Former seat | Status | Returns |
|---|---|---|---|
| Codex GPT-6.2 Sol | PR review, complex escalation; security and code bugs | Permanent since 2026-12-22, low effort, read-only; feedback only, except the sensitive-PR Sol gate; budget applies | In service |
| Codex GPT-6.2 Astra | Council, OpenAI seat | Not active | Only if the owner says so |
| Antigravity Gemini 4 Hydrogen | Council, Google seat | Not active; never an implementer | Only if the owner says so; feedback only |
| Antigravity Gemini Helium (`gemini-helium`) | Performance and code-health scout | Read-only, low effort; one area at a time; never holds a merge | Ask the owner first until Antigravity usage resets; after that, at most 2 checks a week, until 2026-12-30, when the role ends |

Gemini Hydrogen is the only Gemini council seat name. Helium is a scout, not a council seat. (History: the former Gemini 4 Neon council seat is retired; do not use that name.)

Sol gives feedback after the work is done. It never sits in the build loop. Apart from the sensitive-PR Sol gate ([review-and-merge.md](review-and-merge.md#sol-gate-on-sensitive-prs)), where only a coordinator-confirmed serious finding holds a merge, external models never block a merge. Builds use the orchestrator's own family (Claude).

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

- Agents on Main run in one memory-capped group. The host has swap as a cushion; the cap stays the limit.
- At most 3 working agents (implementing or reviewing) and 2 pre-PR checks at once. Go back to 2 agents and 1 check after any out-of-memory kill.
- Single-worker test runs; run typecheck separately from tests.

## AI Council

Council is for real decisions and milestones, not routine work. It never substitutes for PR review.

- Brief: 5 KB or less. No repository browsing; the brief carries what the council needs.
- No fixed-interval council (no six-hourly council).
- Seats: Claude Opus for the Anthropic perspective, and Claude Sonnet (ids in the roster above) for requirements alignment, feasibility and maintainability. Sol may join as a feedback seat.
- GPT Astra and Gemini Hydrogen are not active. They return only if the owner says so.
- ValKhana runs the council at medium effort. This overrides the vendored `council` skill, which asks for high reasoning effort. This is the only place this override is stated; other files link here.
- Load the bare `council` skill through the harness. Do not use a plugin variant.
- A model must not sit on a council that judges work it implemented. Report the conflict and ask the owner.

## External usage budget

- Sol: at most 50 reviews a week, and pause when the weekly Codex usage reaches 50% (owner decision 2026-12-22). Read the percentage in the Codex logs before a run. Measured: 17 reviews took the week from 3% to 8%.
- Sol: low effort, read-only. Put related branches in one run.
- Helium: ask the owner first until Antigravity usage resets; after that, at most 2 checks a week, until 2026-12-30, when the role ends. Stop at the first quota error. T3 cannot show Antigravity quota.
- Spread external usage across the week. Rotate PR sweeps by what changed.
