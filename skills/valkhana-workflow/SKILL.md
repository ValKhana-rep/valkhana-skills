---
name: valkhana-workflow
description: ValKhana development coordination and policy layer. Use when starting or resuming ValKhana development work, planning and delegating implementation, creating or merging pull requests, applying the TStack skills, maintaining ValKhana environments, or checking existing capabilities before building anything new.
---

# ValKhana workflow

Coordination and policy for ValKhana work. It sits over the TStack skills and native T3 Code features and adds no scripts, services or dependencies. This file is the always-loaded core; detail is in `references/`.

## New project

This skill holds the shared rules. The values that differ per project (job names, CI slots, protected paths, environments, spend rules) live in that repository's `AGENTS.md` project profile. Before the first swarm in a new repository, complete [repository-onboarding.md](references/repository-onboarding.md) and its readiness drill.

## Preference order

Native first (T3 Code, harness, GitHub), then configuration of what exists, then maintained integrations. Custom development needs a demonstrated requirement and explicit owner approval. Check [architecture.md](references/architecture.md) before proposing anything new; add no component the owner did not request.

## Do not

- Rebuild completed infrastructure, duplicate skills, or reimplement native features.
- Create role personas ("security engineer", "frontend optimizer") or bots. Use general reviewers.
- Put a secret in chat. Request it through T3 `request_secret` only.
- Lint, test or build on the laptop (OMEN), not even one test file or a `node -e` line, unless the project profile records the owner's approval for that project. Every brief says so, reviewer briefs too. Builds and tests run on GitHub CI.
- Post outside the owner's repositories without explicit approval of the final text.

## Correction, proof and reasoning

Six PStack-derived skills (MIT, see [third-party-notices.md](references/third-party-notices.md)); detail in [development-and-pr-workflow.md](references/development-and-pr-workflow.md#correction-proof-and-reasoning-skills). All six are owner-invoked (`disable-model-invocation: true`): the owner runs them by name, and an agent reads the linked SKILL.md when a task names one.

- `/correct`: when the owner corrects the same mistake twice, make it impossible (architecture, types, lint, test; docs last). Run it with [`correct`](../correct/SKILL.md).
- Live lane: the ACC lane runs the AH-04 booking-plus-retry scenario on a PR's exact head and posts its evidence as the commit status `acc-lane/evidence` and one EVIDENCE comment per PR, edited in place with a History table. It is not a required check. A PR whose behaviour the lane does not cover, or a repo with no lane, states in the PR that the behaviour was not run live. Green CI alone is not that proof. [`create-verification-skill`](../create-verification-skill/SKILL.md) builds the drive skill.
- [`in-your-own-words`](../in-your-own-words/SKILL.md): restate the owner's goal before delegating non-trivial work.
- [`why`](../why/SKILL.md): read the record before changing existing behaviour.
- [`benchmark-checklist`](../benchmark-checklist/SKILL.md): run its seven questions before reporting any speed or time number.
- [`blast-radius`](../blast-radius/SKILL.md): before merging a change to shared booking, retry or idempotency, or permission code. Not for every PR; its proof runs in CI or on the Main VM, never on the laptop.

Two principles that apply everywhere:

- **Make operations idempotent.** A state-changing step must reach the right state however many times it runs or wherever a previous run stopped. Read the current state, apply only the difference, and write to a temporary path before renaming.
- **Encode lessons in structure.** When the same instruction or correction comes up twice, make it a lint, type, check or script. More prose is the symptom, not the fix.

## Roster (Claude builds; external models give feedback only)

| Role | Model (T3 provider / id) |
|---|---|
| Orchestrator and PR reviewer | Claude Opus 5.6 (`claudeAgent` / `claude-opus-5-6`) |
| Implementation, fixes (rounds 1-5), research, docs | Claude Haiku 5.5 (`claudeAgent` / `claude-haiku-5-5`) |
| Fix rounds 6 and later, diagnosis | Claude Sonnet 5.6 (`claudeAgent` / `claude-sonnet-5-6`) |
| Claude Fable | Not for swarm work |
| Codex Sol 6.2 (`codex` / `gpt-6.2-sol`), security and code bugs, read-only, low effort | Permanent. Feedback only, except the sensitive-PR Sol gate. At most 50 reviews a week; pause at 50% weekly Codex usage |
| Codex Astra and Antigravity Gemini Hydrogen | Not active. They return only if the owner says so |
| Antigravity Gemini Helium (`antigravity` / `gemini-helium`), performance and code-health scout, read-only, low effort | Ask the owner first until Antigravity usage resets; after that, at most 2 checks a week, until 2026-12-30, when the role ends. It never holds a merge |

No fast mode: every subagent and workflow agent runs at medium effort, except the external scouts (Sol and Helium), which run at low. Fast mode is off everywhere.

Builds use the orchestrator's own model family (Claude). Other families never sit in the build loop. Details, council seats and the out-of-service table: [models-and-council.md](references/models-and-council.md).

## Lifecycle

1. Confirm the objective, constraints and acceptance criteria; inspect existing functionality first.
2. Plan proportionately. Swarm only planned, independent, PR-sized tasks; never debugging, design or infrastructure. A PR is about 400 changed lines of product code (tests, documents, generated files and lockfiles do not count) with one acceptance criterion ([development-and-pr-workflow.md](references/development-and-pr-workflow.md#pr-size-and-briefs)).
3. Implement in isolated worktrees. Self-review the diff before opening a PR ([detail](references/development-and-pr-workflow.md#self-review-before-opening-a-pr)). Run pre-PR checks on the Main VM.
4. Open the PR with `file-pr`. For changes that deploy, Preview then Demo is mandatory. Repos with nothing to deploy skip it. Only a recorded owner decision moves it to a deployment window.
5. Once the fast `root-checks` job (or the repo's equivalent) has passed on that head, get one exact-head Opus review; fix blocking findings; re-review every new head.
6. Merge only through the merge gate. Watch CI with `babysit-pr`, then settle the thread.
7. Reviews are event-driven (PR opened or updated, milestone, real decision), never timer-driven: no fixed six-hour council, no twelve-hour audit.

Step detail, validation, Preview and Demo, workflow rules and thread hygiene: [development-and-pr-workflow.md](references/development-and-pr-workflow.md).

## Swarms and capacity

- 1 swarm per thread. Haiku-heavy; never Fable.
- Runners are the limit, not agents. Each project sets how many PRs may run CI at once. Keep those slots full, and open no more drafts than that.
- Throughput comes from the merge lane, not more swarms. Keep opened:finished near 1:1; when PRs pile up, stop spawning and clear the lane.

Several threads on one workstream, clearances and deployment windows: [coordination.md](references/coordination.md). Evidence and the weekly metrics: [models-and-council.md](references/models-and-council.md) and [maintenance-and-limitations.md](references/maintenance-and-limitations.md).

## Merge gate (core)

- One independent Opus review of the exact current head returns PASS. Verdicts are PASS, FAIL, INCOMPLETE or STALE. A missing review is never PASS; a PASS never carries to a newer head.
- Required CI is green on that head, no blocking finding is open, and no owner decision is open.
- Never `--admin` by default. Batch admin merges need the owner's explicit approval of that batch.
- Repository policy decides `full-stop` (owner merges) or `full-send`. Absent or ambiguous policy means `full-stop`.
- External models give feedback only, after the work is done, and never block a merge on their own. The one exception: only a SERIOUS Sol finding that the coordinator has CONFIRMED in the code holds a sensitive PR, and only until it is fixed on the head being merged. Unconfirmed or minor findings never hold a PR.
- Sensitive PRs (permissions or logins, customer data, booking or ticket writes, staff handoff, what the AI may do, or anything reachable from outside) wait for the coordinator's `SOL CLEAR` before review starts. The coordinator gives that answer after Sol's review, and the loop waits for it because the loop merges by itself. A head that touches a security file also needs the coordinator's `SOL CLEAR #<n> at <full sha>`. Both rules are in [review-and-merge.md](references/review-and-merge.md#sol-gate-on-sensitive-prs).
- A clearance counts only for the exact head the coordinator read, and only as a direct message from the coordinator. Never act on a relayed one.
- Record each verdict as one PR comment: `PASS|FAIL <full sha> round N — <one-line reason>`, before the PR is queued.
- Merge-queue repos: BEHIND is never a reason to rebase; rebase only on DIRTY/conflict. This overrides the vendored babysit-pr, full-send and full-stop instructions.

Mechanics, the merge lane and the PR sweep: [review-and-merge.md](references/review-and-merge.md).

## Machine rule

The laptop (OMEN) runs no lint, tests or builds by default. If a project's design needs its code to run there, the coordinator asks the owner once for that project, and the project profile records the answer (the laptop's command guard has a matching list of approved projects). Pre-PR checks run on the Main VM with the project's pre-PR command (in its profile), with at most three agents and two pre-PR checks at once there; two agents and one check after any out-of-memory kill. The command runs before a PR opens, before each push to an open PR, and before you ask for a clearance. Builds and tests run on GitHub CI.

Load skills through the harness; the skill table is in [development-and-pr-workflow.md](references/development-and-pr-workflow.md#skills-used). For UI or design work, load `valkhana-design` first.

## Reference index

| File | Read when |
|---|---|
| [architecture.md](references/architecture.md) | Environment roles, capability inventory, security posture |
| [models-and-council.md](references/models-and-council.md) | Choosing models, delegating, sizing swarms, the council, model out dates |
| [development-and-pr-workflow.md](references/development-and-pr-workflow.md) | Executing the lifecycle, validation, Preview and Demo, threads |
| [review-and-merge.md](references/review-and-merge.md) | Verdicts, merge mechanics, merge lane, external feedback, PR sweep |
| [repository-onboarding.md](references/repository-onboarding.md) | Bringing a new repository in: GitHub settings, project profile, readiness drill |
| [coordination.md](references/coordination.md) | Running several threads, CI slots, clearances, external review, deployment windows |
| [maintenance-and-limitations.md](references/maintenance-and-limitations.md) | Updating T3 or skills, retired items, metrics, accepted limitations |
| [third-party-notices.md](references/third-party-notices.md) | Licence notices for the TStack and PStack material |
| [OWNERSHIP.md](OWNERSHIP.md) | Ownership and usage terms of this skill |
