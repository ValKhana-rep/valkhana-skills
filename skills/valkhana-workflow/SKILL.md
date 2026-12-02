---
name: valkhana-workflow
description: ValKhana development coordination and policy layer. Use when starting or resuming ValKhana development work, planning and delegating implementation across Claude, Codex and Antigravity agents, onboarding a new repository, creating, reviewing or merging pull requests, applying the TStack skills (file-pr, babysit-pr, full-stop, full-send, sol-loop, council, leaving-pr-comments), maintaining or updating ValKhana environments, or checking which capabilities the existing environments already provide before building anything new.
---

# ValKhana workflow

## Purpose

This skill is the coordination and policy layer that sits over the existing TStack skills and native T3 Code functionality. It says which model does what, which skill to load at each step, and which review and merge gates are mandatory. It does not replace any skill or tool, and it adds no scripts, services or dependencies.

ValKhana infrastructure development is **closed**. Use what exists; do not rebuild it.

## Baseline and provenance

Baseline: **2026-11-28**. Distilled from the owner's final operational runbook (Runbook 14) and the closeout simplification package, the ValKhana README, the provider-integration closure, the reconciliation matrix, the abandoned-vs-current comparison, the AGENTS.md/CLAUDE.md policy, the approved model allocation and council, the cross-repository workflow reconciliation, the native T3 v0.1.13 acceptance, and the native auto-update assessment. Where these differ, the latest owner decision wins.

## Standing principles

Preference order:

1. Native functionality (T3 Code, harness, GitHub).
2. Configuration of what exists.
3. Existing maintained integrations and reuse.
4. Custom development — only with a demonstrated requirement, evidence that the alternatives are insufficient, a proportionate benefit, and explicit owner approval.

Do not: pursue off-objective research, build unnecessary custom infrastructure, reimplement existing capabilities, duplicate skills, run redundant verification or excessive review cycles, optimize speculatively, run unnecessary benchmarks, reopen completed infrastructure, or make unauthorized public upstream submissions. Keep scope tight to the owner's objective.

## Environments

| Environment | Responsibility |
|---|---|
| Main AWS VM | Authoritative remote development environment: orchestration, implementation, GitHub integration, PR reviews, production workflows. T3 runs under the T3 service account as a user service. |
| Windows Desktop | Local development, administration, remote client. Reaches Main through native T3 linked environments. |
| Auxiliary AWS VM | Auxiliary compute with limited RAM. Not required for the primary workflow or to mirror Main. |

Mobile access is through T3 Connect. Native Stable updates are enabled; Main runs stock T3 v0.1.13 with no managed T3 policy. Environment differences are intentional — never treat them automatically as missing functionality. Capability inventory and evidence classes: [references/architecture.md](references/architecture.md).

## Model roster (all Medium effort)

| Responsibility | Model | T3 provider / model id |
|---|---|---|
| Primary orchestrator | Claude Opus 5.5 | `claudeAgent` / `claude-opus-5-5` |
| Primary implementation | Claude Sonnet 5.5 | `claudeAgent` / `claude-sonnet-5-5` |
| Parallel implementation | Gemini 4 Hydrogen | `antigravity` / `gemini-4-hydrogen` |
| Complex implementation and escalation | GPT-6.2 Sol | `codex` / `gpt-6.2-sol` |

AI Council (separate from PR review): Claude Opus 5.5, Gemini 4 Neon, GPT-6.2 Astra (where supported), Claude Sonnet 5.5. Delegation rules, concurrency limits and council usage: [references/models-and-council.md](references/models-and-council.md).

## Development lifecycle (short form)

1. Receive the owner's requirements.
2. Identify the actual objective, constraints and acceptance criteria.
3. Inspect existing functionality before proposing new implementation.
4. Use native capabilities and maintained integrations.
5. Make a proportionate plan.
6. Delegate suitable work to Sonnet and Hydrogen.
7. Escalate complex problems to Sol.
8. Use isolated worktrees for parallel implementation.
9. Run project-specific deterministic tests.
10. Create or update the PR with `file-pr` and native PR tooling.
11. Obtain independent Opus and Sol reviews of the exact current head.
12. Resolve blocking findings.
13. Re-run both reviews after any head change.
14. Verify all required CI checks.
15. Apply the repository's authorized merge policy via `full-stop` or `full-send`.
16. Complete without unrelated work.

The orchestrator runs this through a native T3 thread, delegates with `delegate_task`, and uses the native PR/CI tools and the skills below. Step-by-step mapping: [references/development-and-pr-workflow.md](references/development-and-pr-workflow.md).

## Skill invocation

**Load the original skill through the harness's skill mechanism before using it; this table is not a substitute.** Claude Code: the Skill tool or `/name`. Codex, Antigravity, OpenCode: native skill discovery, or explicitly ask to "use the `<name>` skill" / read its SKILL.md from the agent's skills directory.

| Skill | When | ValKhana responsibility |
|---|---|---|
| `file-pr` | Ready to open a PR | Prepare, validate and create the PR |
| `babysit-pr` | PR open, waiting on CI or feedback | Monitor events, CI, feedback, merge readiness |
| `full-stop` | Repository policy = manual owner merge | Finish to a verified merge-ready PR; the owner merges |
| `full-send` | Repository policy explicitly authorizes conditional autonomous merge | Finish through a gated autonomous merge |
| `sol-loop` | Bounded independent Sol review/remediation | Sol review loop; ValKhana dual review is still mandatory |
| `council` | Consequential strategic decisions | Multi-provider evaluation |
| `leaving-pr-comments` | Posting review feedback or resolving threads | Standardized PR feedback |

Also vendored but outside the default workflow: `takeover`, `modernize` — use only when relevant.

For UI, design-system, animation, video or 3D work, load `valkhana-design` (ValKhana-authored in this repository); it routes to the right design skill or tool. Load it first: its rules (existing component system wins, one system per project, no paid paths) hold even when a design skill such as `pick-ui-library` loads on its own.

Authorized source and pin: the TStack skills are vendored in `Hurbur/valkhana-skills` from `t3dotgg/tstack`. TStack skill content (instructions and scripts) is unchanged since approved repository commit `6e8f3c71bd228fabab681c6daf923efa01532611`; later approved commits add only a `LICENSE` notice file to each folder, enforced by CI. Install only from an approved commit that includes those notice files. `valkhana-workflow` itself is installed from the same repository at its own approved commit, which is recorded at install time.

`t3-workflows` is T3's own skill for authoring and running durable T3 workflows. It is present on some machines and is not part of this repository. Use it only when the task involves T3 workflows.

Rules:

- Reference skills by canonical name. Never modify, fork or re-create them; no custom loader, dispatcher or dependency manager.
- If a skill distributed by `Hurbur/valkhana-skills` is missing in an environment, restore it with the Skills CLI from that repository at the approved pinned commit; do not upgrade unrelated skills. Other skills (for example `t3-workflows`) come only from their own authorized source, never from this repository. If a harness cannot load a skill, report the limitation; do not recreate it.
- ValKhana policy below wins over any generic skill behavior (single-reviewer loops, autonomous merge, "ready for review" defaults, and so on).

## Mandatory PR review and merge policy

Non-negotiable for every ValKhana repository:

- An independent **Claude Opus 5.5** review and an independent **GPT-6.2 Sol** review, both on the **exact current PR head SHA**.
- No self-review: the implementing agent or model does not review its own change. Reviewers work independently from the diff, not from each other's findings.
- No unauthorized model substitution. If a mandatory reviewer is unavailable, the PR stays not-ready.
- New commits invalidate prior verdicts until both reviewers re-review the new head.
- Blocking findings are resolved. Deterministic GitHub Actions CI passes. Required rulesets and branch protection are respected. Never bypass protection or use admin merge overrides.
- If independence or any gate cannot be satisfied: stop the merge and report.
- GitHub does not itself enforce the two AI approvals (reviewer identities may lack write access to submit formal approvals). Record verdicts as PR comments or thread outputs pinned to the head SHA.
- **full-stop:** load `full-stop`; apply the ValKhana gates before presenting the PR as merge-ready; the owner merges via the GitHub UI or another explicitly authorized mechanism (for example `gh pr merge --match-head-commit <reviewedSha>`).
- **full-send:** only where repository policy authorizes it; load `full-send`; merge only when all gates pass. Generic full-send behavior never overrides ValKhana review requirements.
- Precedence: owner-approved requirements and repository policy decide merge behavior; skills supply procedures; this skill supplies cross-project context and mandatory requirements. Conflicts affecting security, reviewer independence or merge authorization → stop and report.
- Never post public communications (upstream issues, discussions or PRs, comments on others' repositories) without explicit per-action owner approval of the final text. PR activity in the owner's own repositories is normal.

### Choosing full-stop or full-send

Read the repository's AGENTS.md/CLAUDE.md merge policy. If it explicitly authorizes conditional autonomous merge, use `full-send` within its stated conditions. If the policy is absent or ambiguous, use `full-stop`. The validation repository `Hurbur/valkhana-github-pilot` is full-stop.

Validation status: manual merge through full-stop is demonstrated end to end. Conditional autonomous merge through full-send is supported by policy and skills but **not independently validated end to end** — never claim otherwise.

## Production PR system vs pilot-v6

The production PR system is repository-agnostic once access and configuration exist: TStack skills, native T3 PR and CI tools, the existing GitHub App integration, event-driven PR monitoring, independent reviewers, repository policy files, deterministic CI with rulesets, and an optional daily PR reconciliation report.

pilot-v6 is an optional, owner-triggered durable T3 review workflow on Main, bound to the validation repository. Its restrictions do not apply to production, it is not required per repository, and its absence does not mean PR capability is missing. Details: [references/architecture.md](references/architecture.md).

## Retired — do not resurrect

The Wave 17 custom upgrade framework, Policy A, the pinned root-owned reviewer binary, pilot-v7 / pilot-v7r2, pilot-v7-reconciler, `codex-reviewer-ro`, Monitor C and codex-monitor are retired. Do not revive, rebuild or depend on them.

## Reference index

| File | Read when… |
|---|---|
| [references/architecture.md](references/architecture.md) | You need environment roles, the capability inventory and evidence classes, production vs pilot-v6, or the security posture (restricted reviewer, G1/G3). |
| [references/models-and-council.md](references/models-and-council.md) | You are choosing a model, delegating work, sizing concurrency on Main, or convening a council. |
| [references/development-and-pr-workflow.md](references/development-and-pr-workflow.md) | You are executing the lifecycle and need the step-to-tool/skill mapping or native T3 tool purposes. |
| [references/repository-onboarding.md](references/repository-onboarding.md) | You are bringing a new repository into ValKhana development. |
| [references/maintenance-and-limitations.md](references/maintenance-and-limitations.md) | You are updating T3, the Claude CLI or skills, recovering from a failed update, or checking whether a limitation is already accepted. |
| [references/third-party-notices.md](references/third-party-notices.md) | You need the licence notice for the TStack skills distributed from this repository. |
| [OWNERSHIP.md](OWNERSHIP.md) | You need the ownership and usage terms of this skill. |

## Final operational state

- Infrastructure development: **closed**.
- Routine maintenance: **enabled**.
- Product development: **ready**.

When the owner provides a product, requirements and a repository, proceed with the established development workflow rather than reassessing or rebuilding ValKhana. Use the existing skills and native T3 capabilities as the operational foundation.
