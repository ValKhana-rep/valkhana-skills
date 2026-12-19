# Repository onboarding

Read this when you are bringing a new repository into ValKhana development.

Back to [SKILL.md](../SKILL.md).

A new repository needs no new server, custom service, orchestration framework, reviewer infrastructure or infrastructure phase. Onboarding is ordinary configuration.

## Required steps

1. Create or identify the GitHub repository.
2. Add project-specific deterministic GitHub Actions CI:
   - actions pinned by full commit SHA;
   - `permissions: contents: read`;
   - `persist-credentials: false` on checkout;
   - runs on every PR to the default branch and on `merge_group` (for the merge queue);
   - generates its test list automatically, not from a shared hand-edited file;
   - no path filter on the required job.
3. Add a ruleset on the default branch: require a pull request; required status check = the CI job name (strict); block force-push and deletion; no bypass actors.
4. Extend the existing GitHub App's repository access where needed (owner action in the GitHub App installation settings).
5. Extend the existing, appropriately scoped Git credentials. Never copy broad tokens.
6. Add `AGENTS.md` and `CLAUDE.md` (CLAUDE.md points to AGENTS.md).
7. Reference `valkhana-workflow` from them.
8. Declare the review rule: one independent Claude Opus 5.5 review of the exact current head, per [review-and-merge.md](review-and-merge.md). External models give feedback only.
9. Declare the merge policy: `full-stop`, or conditional `full-send` together with its conditions.
10. Clone and register the repository as a T3 project on Main (`t3_project_clone` / `t3_project_create`, or the T3 UI).
11. Confirm repository identity and native PR tooling — for example, `pull_request_list` succeeds and checks are visible.
12. Start development with the model roster and skills.

Repository instructions must stand alone for repository-specific requirements (never depend entirely on skill discovery) and must not duplicate the whole skill.

## Optional

- Daily PR reconciliation report workflow.
- A repository-specific durable review workflow — only when genuinely needed (see [architecture.md](architecture.md#production-pr-system-and-pilot-v6)).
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

## Pull requests
- Every PR needs one independent Claude Opus 5.5 review of the exact current
  head SHA, returning PASS. The implementing model never reviews its own
  change. New commits require a fresh review.
- Do not substitute a reviewer. If the Opus review or a gate cannot be
  completed, keep the PR not-ready and report.
- Blocking findings must be resolved and required CI must pass.
- Never bypass branch protection. Never use admin merge by default; a batch
  of admin merges needs the owner's explicit approval of that batch.

## Merge policy
- [full-stop: agents prepare a verified merge-ready PR; the owner merges.]
- [or: full-send permitted only when: <conditions>.]

## Public communication
- Never post outside this repository without explicit owner approval of
  the final text.
```

`CLAUDE.md` contains a single line pointing to `AGENTS.md` (for example `See AGENTS.md.` or `@AGENTS.md`).
