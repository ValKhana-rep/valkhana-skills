# Development and PR workflow

Read this when you are executing the lifecycle and need the step-to-tool mapping, the validation rules, Preview and Demo, workflow rules, or thread hygiene.

Back to [SKILL.md](../SKILL.md).

## How the lifecycle runs

The orchestrator (Claude Opus) works in one native T3 thread per workstream. It plans, then delegates with `delegate_task`, using isolated worktrees for parallel or PR-bound work. Delegates follow the TStack skills for PR procedure. GitHub operations go through native T3 PR and CI tools. The orchestrator checks the result against the owner's acceptance criteria.

## Step mapping

| # | Step | Tools and skills |
|---|---|---|
| 1 | Receive requirements | The workstream thread |
| 2 | Objective, constraints, acceptance criteria | Repository AGENTS.md or CLAUDE.md; ask the owner only when genuinely blocked |
| 3 | Inspect existing functionality | Read the code; check [architecture.md](architecture.md) |
| 4 | Use native capabilities and maintained integrations | Native T3 tools; existing libraries |
| 5 | Plan proportionately | Orchestrator; `council` only for real decisions |
| 6 | Delegate implementation | `orchestrator_capabilities` once per thread, then `delegate_task` at medium effort (Haiku; Sonnet from fix round 6) |
| 7 | Diagnosis | Sonnet; never swarm debugging |
| 8 | Parallel work | `delegate_task` with `isolation:"worktree"`; 1 swarm per thread |
| 9 | Pre-PR checks | The project profile's pre-PR command, on the Main VM; see Validation below |
| 10 | Open the PR | Self-review first ([detail](#self-review-before-opening-a-pr)); `file-pr`; `pull_request_create`; `link_pull_request` |
| 11 | Preview, then Demo | See Preview and Demo below |
| 12 | Exact-head Opus review | Start only after the fast `root-checks` job (or the repo's equivalent) has passed on that head. One `delegate_task` review; `pull_request_read` with `include: ["diff"]` pinned to the head. Brief rules: [review-and-merge.md](review-and-merge.md#reviewer-brief) |
| 13 | Resolve findings | Implementer fixes; `pull_request_respond` or `leaving-pr-comments` for threads |
| 14 | Re-review every new head | Prior verdicts are STALE |
| 15 | Verify required CI | `pull_request_read` with `include: ["checks"]`; `ci_logs`; `ci_rerun`; `babysit-pr` |
| 16 | Merge | The merge gate in [review-and-merge.md](review-and-merge.md) |
| 17 | Settle | `unwatch_pull_request`; receipt to the owner; `catch-up` for stale threads |

## Skills used

Load each skill through the harness before using it. Never modify or re-create a skill. Where another skill from this repository (for example `full-send`, `full-stop`, `babysit-pr`, `file-pr`, `modernize`, `council` or `catch-up`) disagrees with this policy on the merge gate, rebasing, running tests or which `gh` to use, this policy wins.

| Skill | Use |
|---|---|
| `file-pr`, `babysit-pr`, `leaving-pr-comments` | Open a PR, watch it, post feedback. BEHIND override: on merge-queue repos BEHIND is never a reason to rebase (see [review-and-merge.md](review-and-merge.md#merge-mechanics)) |
| `full-stop`, `full-send` | Merge policy (see the merge gate). The same BEHIND override applies |
| `council` | Real decisions and milestones only |
| `sol-loop` | Not used in builds. While other families are feedback-only, Sol output is feedback after the work is done, never inside the build loop |
| `catch-up` | Stale thread: DROP or CONTINUE |
| `modernize` | Situational; load only when relevant |
| `correct`, `create-verification-skill`, `why`, `in-your-own-words`, `benchmark-checklist`, `blast-radius` | PStack-derived; see [Correction, proof and reasoning skills](#correction-proof-and-reasoning-skills) |

## Correction, proof and reasoning skills

- **`correct`.** Trigger: the owner corrects the same mistake a second time. Fix the class at the highest level that works (architecture, then types, then a lint whose error names the fix, then a test, docs last). Each class is one PR within the [size limit](#pr-size-and-briefs), and each new check must fail on a real past mistake (cite the PR and SHA). Exceptions need the owner's approval. CI workflows, merge gates and rulesets are Full Stop areas (the full list is in [Self-review](#self-review-before-opening-a-pr), item f).
- **Live lane.** The ACC lane runs the AH-04 scenario (the Azure Haven booking with a retry that must not duplicate) on a PR's exact head SHA and posts its evidence as the commit status `acc-lane/evidence` and one EVIDENCE comment per PR, edited in place with a History table (no artifact). It is not a required check. `create-verification-skill` builds the repo's verify skill and its feature map. A PR that changes the ACC lane (`.github/workflows/acc-lane.yml` or `agent/lane/`) updates `.claude/skills/verify-acc/` in the same PR. For behaviour the lane does not cover, and for repos without a lane, state in the PR that the behaviour was not run live.
- **`blast-radius`.** Trigger: before merging a change to shared booking code, retry or idempotency code, or permission code. It is not for every PR. It proves the one fact the change is safe because of, by running real code on the Main VM or in CI, never on the laptop.
- **`in-your-own-words`.** Trigger: before delegating non-trivial work. Put the restated goal, problem, done-state and out-of-scope items at the top of the brief.
- **`why`.** Trigger: before changing existing behaviour. Read the commits and PR discussions that introduced it (`git log -S`, `git blame`, `gh pr view --comments`). If the record gives a reason, the change must address it or say why it no longer applies.
- **`benchmark-checklist`.** Trigger: before reporting any speed or time number, in a PR, a comment or to the owner. Measure on the Main VM or in CI, not the laptop. A number with no run count, range and limiter is inconclusive.
- **Make operations idempotent.** Design each state-changing step to converge to the correct state however many times it runs. Derive each step from the state that exists, not from what the last run meant to do. Anything a run leaves behind (a lock, a temp file, a claimed job) must be recognizable as stale by the next run.
- **Encode lessons in structure.** If a lesson can be enforced by a lint, type, check or script, do that instead of adding a rule to prose. Keep prose only for judgment calls, and give it an example of the failure.

## PR size and briefs

- About 400 changed lines of product code per PR (owner decision 2026-12-23). Tests, documents, generated files and lockfiles do not count. Split larger work into PR-sized tasks. A PR that stays larger says why in one line of its text.
- One acceptance criterion per PR.
- A bug fix proves the bug first: tests alone, failing in CI for the expected reason, then the fix.
- The implementation brief carries its acceptance criteria and any accepted limitations (`L-n`) from the workstream's `POLISH-BACKLOG.md`.

### Self-review before opening a PR

Before the PR is opened, the implementer re-reads its own diff (`git diff origin/<base>...HEAD`, where `<base>` is the PR's base branch, normally `main`) against the reviewer's checklist. The fixer does the same before each fix push, against the same base. Check:

- (a) The PR's one acceptance criterion is met. Say how, in one line.
- (b) Nothing is outside the scope, and the diff has about 400 changed lines of product code or fewer (tests, documents, generated files and lockfiles excluded), or the PR says in one line why not.
- (c) No secrets or key-shaped strings. gitleaks scans every commit. Use plain placeholders such as "test-token".
- (d) Tests are added or updated where behaviour changed. They run on Main pre-PR checks and CI, never on the laptop.
- (e) Docs and links are updated if a path or heading moved.
- (f) Full Stop areas are named so the reviewer can flag them: security or authorization policy, infra or credentials, CI workflows, spend.

The implementer's result goes in the PR body under a "Self-review" heading, as a short checklist. The fixer records its self-review in that same section of the PR body, updating it before each fix push; it does not post a separate comment. Self-review does not replace Main pre-PR checks or the independent Opus review.

## Validation

- Pre-PR checks run on the Main VM with the project profile's pre-PR command, tests on a single worker. At most three working agents and two pre-PR checks at once on Main; two agents and one check after any out-of-memory kill.
- The pre-PR command must mirror the fast CI job completely, sub-projects with their own configuration included. A folder that neither runs on is never checked: find such gaps and list them.
- Run it before a PR opens, before each push to an open PR, and before asking for a clearance.
- The laptop runs none of these. It also runs no single test file and no one-line script such as `node -e`. The only exception is code the owner approved once for that project, as recorded in the project profile. Builds and tests run on GitHub CI, which is public and unlimited.
- Changes that deploy attach Preview and Demo evidence under a heading named "Validation" in the PR body (see below).

## Preview and Demo

Scope: mandatory for any change that deploys to an environment in the project profile, such as the Hub (Preview first, then Demo). Not applicable to repositories with nothing to deploy, such as this skills repository. Record both results under the PR's "Validation" heading, with the head SHA each one ran on. A Preview result on an older head does not count for Demo.

The owner may decide that a repository deploys merged changes together in a window instead. The project profile then records that decision with its date. Each PR states what was not run live, and the window has its own runbook and evidence: [coordination.md](coordination.md#deployment-window). Without a recorded owner decision, every deploying PR needs its own evidence.

## Workflow rules

- A workflow stage never returns `null`. A null return silently drops its task: one run lost 7 tasks. Return a placeholder object instead.
- After any workflow, check that every task produced its commit. Do not assume success from the summary.

## Threads and memory

- One orchestrator thread per workstream (for example ACC build, Hub deploy, Azure Haven, Ops and CI). Keep its state in a `TASKS.md`-style file.
- Settle a thread when its workstream is done. Show the list of stale threads first when the owner's threads are involved; `catch-up` handles the rest.
- Child threads report back to the coordinating thread when they finish, at each phase, and on any blocker, with `t3_thread_send` in queue mode.
- Thread groups are for viewing only, not for coordination.
- Delegates never poll or sleep. Report and end.
- More than one thread on a workstream: use the roles, slots and clearance rules in [coordination.md](coordination.md).
- Keep standing instruction files and memory short and current: one CURRENT operating-model note. Workflows belong in skills, not in memory.

## Review rules (summary)

- The Opus reviewer works from the diff and the exact head SHA, not from other findings.
- The implementing model never reviews its own change.
- Any new commit voids the prior verdict.
- Only the Opus gate review can block a merge, plus a coordinator-confirmed serious Sol finding on a sensitive PR (see the Sol gate). Other external feedback never blocks. If the Opus review cannot be completed, see the merge gate in [review-and-merge.md](review-and-merge.md).
- Reviews are event-driven: a PR opened or updated, a milestone, or a real decision. Never on a timer.

## Native T3 tools

| Tool | Purpose and when |
|---|---|
| `orchestrator_capabilities` | Lists providers, models and options. Call once per thread before the first `delegate_task`. |
| `delegate_task` | Starts a child on a chosen provider and model. Use `isolation:"worktree"` for a separate checkout or PR. |
| `task_status` and `task_cancel` | Inspect or stop a delegate. Do not poll; follow the delegate's `next`. |
| `pull_request_create` | Opens a PR and links it to the thread. |
| `pull_request_read` | Reads a PR with `include` set to `checks`, `body`, `threads`, `comments` or `diff`. |
| `pull_request_list` | Lists PRs; also confirms repository access. |
| `pull_request_review` | Submits a review. Approving requires `expectedHeadSha`. |
| `pull_request_respond` | Replies to or resolves review threads. |
| `pull_request_merge` | Merges with `expectedHeadSha`. Only under an authorized merge policy. |
| `ci_logs` and `ci_rerun` | Read failing check logs; rerun checks. |
| `watch_pull_request` and `unwatch_pull_request` | Event-driven monitoring. No sleep loops. Unwatch before handing back. |
| `link_pull_request` and `link_pull_requests` | Link PRs the thread created or pushed to. |
| `read_pull_request_guide` and `write_pull_request_guides` | Read or write repository review guides. |

Tool availability can differ by harness, and some tools load on demand. Load a tool before calling it. If a tool is unavailable, report it; do not build a replacement.
