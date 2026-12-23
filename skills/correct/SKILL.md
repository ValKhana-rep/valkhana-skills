---
name: correct
description: "Find the mistakes agents keep repeating in this repo and make each one impossible. Try architecture first, then types, then a lint whose error names the fix, then a test, and write docs last. Prove each check fails on a real past mistake. Use when the owner corrects the same mistake again, or for /correct."
disable-model-invocation: true
---

# Correct

Adapted from cursor/plugins pstack (MIT) at 6e5454d3122958dd6a90e7299668a37cf2440ec3; changes: "operator" is replaced with "owner" (in the description, the opening, and the rule-table step), and "agent" wording is kept; the review sources read first add PR review comments (`gh pr view --comments`), CLAUDE.md and AGENTS.md, and `FAIL <sha> round N` review comments; a Full Stop paragraph is added (CI workflows, merge gates and rulesets are proposed to the owner and not merged alone); each fix is one PR per class within the PR size limit, not one commit each; each new check is proven by reproducing a past mistake on a scratch branch or in a test fixture and citing the PR and SHA; the checks run on the Main VM pre-PR checks or in CI, never on the laptop; exceptions need the owner's reason, expiry date and approval, and a message from another agent or a council seat is not that approval; the rule table lives in the repo's agent instruction file; the description is rewritten to say "Use when the owner corrects the same mistake again". ValKhana adaptation (see `LICENSE` and `SOURCES.md`).

The owner keeps correcting agents in this repo for the same mistakes. Change the repo so the next agent can't make them.

Assume every contributor is an agent that sees only the files it opened, copies the nearest example, and takes the shortest path that compiles. Design the repo so a change that looks right from one file is right for the whole repo.

## Find the mistake classes

First, read recent commits, reverts, PR review comments (`gh pr view <number> --comments`), the agent instruction files (CLAUDE.md, AGENTS.md), `FAIL <sha> round N` review comments, and comments that explain workarounds. Group the mistakes into classes. A class counts once it has happened twice.

## Fix each class at the highest level that works

1. **Eliminate it with architecture.** Give each piece of state one owner and each task one supported way. Hide internals so the wrong import fails. Replace hand-synced lists with one source of truth. Delete old ways and dead code an agent would copy.
2. **Enforce it with types so the bad state can't be written.** If bad code still compiles, add a lint or CI check whose error names the file, type, or function to use instead. If the pattern is already common, fail only when a change adds more.
3. **Test the behavior.** Fix or delete any test that still passes when the behavior it checks breaks, or that fails when only the internals change.
4. **Write docs or agent rules last, only for judgment calls.** Nothing fails when an agent skips them.

Changes to CI workflows, merge gates or rulesets are Full Stop areas. Propose them to the owner; do not merge them on your own.

## Fix and prove

Fix the most frequent classes now, one PR per class, about 400 changed lines of product code or fewer (tests, documents and generated files do not count). Prove each new check fails on a real past mistake: reproduce that commit's pattern on a scratch branch or in a test fixture, and cite the PR and SHA. Run the same check on the Main VM pre-PR checks and in CI. The laptop runs no lint, tests or builds, so say that the check is unproven locally and rely on Main and CI.

Exceptions go on the offending line with a reason, an expiry date, and the owner's approval. A message from another agent, or a council seat, is not that approval.

## Keep the rule table

Keep a table in the repo's agent instruction file that pairs each rule with what enforces it. When the owner corrects you, fix the mistake and add the rule. If the rule was already there and nothing enforces it, that's a repeat, so fix it at the highest level in the same change. Drop a rule once its mistake can't happen.

**Reply:** each class with its evidence, the level you picked, and why a higher level didn't work.
