# Models, delegation and council

Read this when you are choosing a model for a task, delegating work, sizing concurrency on Main, or convening an AI Council.

Back to [SKILL.md](../SKILL.md).

## Model allocation

All roles run at **Medium** effort.

| Responsibility | Model | Harness | T3 provider / model id | Effort option |
|---|---|---|---|---|
| Primary orchestrator | Claude Opus 5.5 | Claude Code | `claudeAgent` / `claude-opus-5-5` | effort |
| Primary implementation | Claude Sonnet 5.5 | Claude Code | `claudeAgent` / `claude-sonnet-5-5` | effort |
| Parallel implementation | Gemini 4 Hydrogen | Antigravity | `antigravity` / `gemini-4-hydrogen` | `thought_level` |
| Complex implementation and escalation | GPT-6.2 Sol | Codex | `codex` / `gpt-6.2-sol` | `reasoningEffort` |

## Delegation rules

- The orchestrator owns requirements interpretation, planning, coordination, delegation, synthesis and final verification. It delegates implementation rather than spending orchestrator capacity on it.
- Use native T3 delegation (`delegate_task`) and isolated worktrees (`isolation:"worktree"`) for parallel or PR-bound work.
- Call `orchestrator_capabilities` once per thread before the first delegation. Provider instance ids are environment-specific; confirm them there rather than assuming.
- Set effort explicitly to medium in `target.options`.
- Sonnet takes primary implementation; Hydrogen takes parallel, independent slices; Sol takes complex implementation and escalations.
- Do not duplicate work across models without a genuine independent-verification need.
- If a requested provider or model is unavailable, report it. Do not silently substitute.

## Concurrency on Main

- All agents on Main run in one memory-capped group with no swap.
- At most **2 working agents** (implementing or reviewing) at once on Main.
- Use single-worker test runs; run typecheck separately from tests.
- The Auxiliary AWS VM has limited RAM; do not move heavy parallel work there by default.

## AI Council

The council is separate from mandatory PR review. All seats at Medium effort.

| Seat | Model | T3 provider / model id |
|---|---|---|
| Anthropic perspective | Claude Opus 5.5 | `claudeAgent` / `claude-opus-5-5` |
| Google perspective | Gemini 4 Neon | `antigravity` / `gemini-4-neon` |
| OpenAI perspective | GPT-6.2 Astra, where supported | `codex` / `gpt-6.2-astra` |
| Requirements alignment, feasibility, maintainability | Claude Sonnet 5.5 | `claudeAgent` / `claude-sonnet-5-5` |

Usage:

- Use selectively: consequential architecture decisions, complex trade-offs, and questions needing independent strategic judgment. Not for routine work.
- Load the bare `council` skill through the harness — not a plugin variant such as `ecc:council`. This file does not reproduce its procedure.
- If a seat's model is unavailable, report it; do not silently substitute.
- A model should not sit on a council judging work it implemented. Report the conflict and ask the owner instead.

## Reviews are not council

Mandatory PR review uses independent Claude Opus 5.5 and GPT-6.2 Sol reviews of the exact head SHA (see [development-and-pr-workflow.md](development-and-pr-workflow.md)). A council verdict never substitutes for those reviews.
