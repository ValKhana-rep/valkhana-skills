# Repository onboarding

Read this when you are bringing a new repository into ValKhana development, or checking that an existing one is set up completely.

Back to [SKILL.md](../SKILL.md).

A new repository needs no new server, custom service, orchestration framework or reviewer infrastructure. Onboarding is ordinary configuration, plus a short project profile that gives the shared workflow its project values.

## What is shared and what is per project

| Part | Reusable as it is | Needs project work |
|---|---|---|
| Skills, roles, review rules, clearances, coordination | Yes | No |
| GitHub App and agent credential | Yes | The owner adds the repository |
| CI workflow and ruleset | Pattern only | Yes, steps 2 and 3 |
| Pre-PR check on the Main VM | Pattern only: today's script is written for the first project's Python tools | Yes, one command per repository |
| Durable PR loop (review, fix, merge) | **No.** It is pinned to one repository, one checkout and one notify thread | A versioned copy with its own profile and refusal fixtures, only when the volume needs it |
| Live verification lane | Pattern only | Built with `create-verification-skill` |
| Preview and Demo | Rules only | Hosts, backups and runbook |

Without the durable loop, use the manual lane: one exact-head review delegate, then a gated merge with the reviewed SHA. All gates stay the same.

## Required steps

1. Create or identify the GitHub repository. Decide public or private first: public repositories get free standard runners, and every PR text is public.
2. Add project-specific deterministic GitHub Actions CI:
   - actions pinned by full commit SHA;
   - `permissions: contents: read`;
   - `persist-credentials: false` on checkout;
   - runs on every PR to the default branch and on `merge_group` (for the merge queue);
   - a fast `root-checks` job (format, lint, types, secret scan, unit tests, links) that finishes well before the slow jobs;
   - one final gate job that needs every other job and fails unless each one is `success`. Only this job is required;
   - generates its test list automatically, not from a shared hand-edited file;
   - no path filter on `pull_request` or `merge_group`;
   - with a merge queue, no full run on push to the default branch. The queue already tested that exact SHA. If a cache needs it, keep a push run that is path-filtered to the lockfiles and other cache-key files;
   - superseded PR runs are cancelled; merge queue runs never are.
3. Set the repository and its ruleset as in [GitHub settings](#github-settings).
4. Extend the existing GitHub App's repository access where needed (owner action in the GitHub App installation settings).
5. Extend the existing, appropriately scoped Git credentials. Never copy broad tokens. Note the expiry date and set a reminder one week before it.
6. Add `AGENTS.md` with the [project profile](#project-profile), and `CLAUDE.md` that points to it.
7. Reference `valkhana-workflow` from them.
8. Declare the review rule: one independent Claude Opus review of the exact current head, per [review-and-merge.md](review-and-merge.md). External models give feedback only, except for the Sol gate.
9. Declare the merge policy: `full-stop`, or conditional `full-send` together with its conditions.
10. Add the pre-PR command to the Main VM. It runs the same steps as `root-checks`, with the same tool versions. It must cover all product code: an excluded folder is never linted anywhere.
11. Add `changelog.d/` with one file per PR. A shared changelog file causes merge conflicts between parallel PRs.
12. Clone and register the repository as a T3 project on Main (`t3_project_clone` / `t3_project_create`, or the T3 UI).
13. Confirm repository identity and native PR tooling: for example, `pull_request_list` succeeds and checks are visible.
14. Run the [readiness drill](#readiness-drill). Start a swarm only after it passes.

Repository instructions must stand alone for repository-specific requirements (never depend entirely on skill discovery) and must not duplicate the whole skill.

## GitHub settings

| Setting | Value | Why |
|---|---|---|
| Ruleset on the default branch | Require a pull request; block force-push and deletion; no bypass actors | Nobody, agents included, can skip the gate |
| Required status check | The one gate job, strict | One name to require; new jobs join the gate, not the ruleset |
| Merge queue | On, squash, when more than a few PRs a day are expected | Without it, every merge makes the other PRs out of date and costs each a new head, CI run and review |
| Allow auto-merge | On with a merge queue | `gh pr merge` cannot enqueue without it |
| Merge methods | Squash only; delete branches on merge | One commit per PR |
| Secret scanning and push protection | On | Catches a key before it is public |
| Code scanning | Default setup | Runs on the default branch too; the project profile names who may dismiss its alerts |
| Two-factor for the organization | Required | Owner action |

A repository with few PRs can leave the queue off. Then a PR that is behind needs a clean merge of the base, and a delta review of the new head is enough. The coordinator compares the PR's own patch before and after (`git range-diff <old-base>..<old-head> <new-base>..<new-head>`, or the two diffs against the base). If the patch is unchanged, the coordinator sends a new clearance for the new head without a new Sol run. A clearance never carries over by itself. Security and Full Stop files always need a full new look.

## Project profile

Put this table in `AGENTS.md`. The shared rules read their project values from it. Leave no row empty: write "none" and why.

| Value | Example |
|---|---|
| Fast check and required check | `root-checks`, `ci` |
| Pre-PR command | `~/prepr/prepr-check.sh <repo>` |
| Where lint, tests and builds must not run | the owner's laptop, including `node --test` and one-line scripts |
| Code approved to run on the owner's laptop | none (default), or what the owner approved, with the date |
| Jobs in one PR run, runners available, PRs in CI at once | 10, 20, 2 |
| Security files and exemptions (clearance needed) | guards, permission checks, tokens, redaction, sessions |
| Full Stop paths | `.github/`, `deploy/`, `AGENTS.md`, `SECURITY.md`, credentials and roles |
| Sensitive areas (external review before merge) | customer data, booking writes, staff handoff, what the AI may do, public endpoints |
| Environments | Preview, Demo, and what is made by hand on each |
| Deployment mode | per PR; or window (the owner's decision, words and date) |
| Who may dismiss code-scanning alerts | the owner; agents never do |
| Spend rules | which services may cost money, and the cap |
| Parked by the owner | items nobody raises again until the owner does |

## Readiness drill

Do this once with small, disposable PRs. Close them afterwards; do not merge the failing ones.

1. A documents-only PR goes through the pre-PR check, CI, review and merge.
2. A PR with a failing test is refused by the gate job.
3. The secret scan stops a test string. Use a pattern that only a test rule of this project matches, never the format of a real provider's key, and do not bypass push protection. Record which control stopped it.
4. A PR that touches a Full Stop path is not merged without `FULL STOP OK #<n> at <full sha>` that quotes the owner's approval.
5. A push after a PASS makes that PASS stale.
6. The agent credential can open, comment on, merge and re-run. Check its scope by reading its repository list. Never try a write outside it.
7. If the project deploys: a backup is restored on a scratch site.

Record the date and results in the repository. A failed point is fixed before real work starts.

## Optional

- Daily PR reconciliation report workflow.
- A repository-specific durable review workflow, only when genuinely needed (see [architecture.md](architecture.md#production-pr-system-and-the-durable-pr-loop)).
- A test-floor check, so that a PR cannot remove or rename a test without a written reason.
- A local Windows Desktop checkout.

## AGENTS.md template

Adapt the bracketed parts. Keep it short; the skill carries the cross-project context.

```markdown
# Agent instructions

This repository follows the ValKhana development workflow. Load the
`valkhana-workflow` skill for roles, lifecycle and tooling. The rules
below are mandatory here even if that skill is unavailable.

## Build and test
- Install: [command]
- Test: [command]
- Required CI check: [job name]

## Project profile
[the table from repository-onboarding.md, filled in]

## Pull requests
- Every PR needs one independent Claude Opus review of the exact current
  head SHA, returning PASS. The implementing model never reviews its own
  change. New commits require a fresh review.
- Do not substitute a reviewer. If the Opus review or a gate cannot be
  completed, keep the PR not-ready and report.
- Blocking findings must be resolved and required CI must pass.
- Sensitive areas need the coordinator's clearance for the exact head.
- Never bypass branch protection. Never use admin merge by default; a batch
  of admin merges needs the owner's explicit approval of that batch.
- Changelog: add `changelog.d/<branch-slug>.md`; never edit CHANGELOG.md.

## Merge policy
- [full-stop: agents prepare a verified merge-ready PR; the owner merges.]
- [or: full-send permitted only when: <conditions>.]

## Public communication
- Never post outside this repository without explicit owner approval of
  the final text.
```

`CLAUDE.md` contains a single line pointing to `AGENTS.md` (for example `See AGENTS.md.` or `@AGENTS.md`).
