---
name: catch-up
description: Trigger this if the user says 'catch up' or 'catch me up'. Checks a stale thread against main and GitHub, then either drops the work or continues it with a short plain-English summary.
---

# Catch up

Bring the user back into an old thread with little reading, or close the thread cleanly when its work is no longer needed. ValKhana adaptation of the TStack `catch-up` skill (see `LICENSE` and `SOURCES.md`).

A "catch up" request authorizes: closing this thread's own PRs and issues, rebasing its own branch with `--force-with-lease`, stopping its own task-started processes by recorded handle, removing its own worktree after the checks in step 4, and settling the thread. It never authorizes merging or closing anyone else's PR or issue. Use `leaving-pr-comments` for every GitHub comment, and post only in repositories the owner controls.

## 1. Check the work against live state

Fetch `origin` and check the live facts, not memory:

- Is our PR already merged or closed?
- Does the problem still exist on the default branch, or was it fixed, removed or made obsolete by newer code?
- Has someone else already merged or opened a further-along fix?
- Is it still worth the owner's attention?

Recorded facts from earlier sessions are claims to verify, not results to trust. Before acting on an inherited claim, check it against git and GitHub; do not redo work that is already verified.

## 2. Decide: DROP or CONTINUE

- **DROP** only on clear evidence (merged or superseded work, a closed problem, a teammate's merged fix).
- **CONTINUE** when the work is still needed, or when dropping is borderline.
- Unsure: CONTINUE, or ask the owner. Never guess a DROP.

## 3A. DROP: close, notify, clean up, settle

0. **Owner's threads first:** if the thread is the owner's, show the owner the proposed-action list (section 6) and wait for the go-ahead before closing anything.
1. **Close** this thread's open PRs and issues that we opened, each with a one-line reason. If the work went into someone else's open PR, leave the shared issue open for that PR to close.
2. **Notify** only where the thread's PR was closed in favour of a different open PR: a short comment on that PR linking ours.
3. **Clean up** by recorded handle only: task ID, PID (after checking its command line), or database or branch name you created. Never clean up by port, process name or pattern. Leave shared data, unrecorded items and uncommitted user files alone, and list them. Call `unwatch_pull_request` if the thread is watching a PR.
4. **Settle** with `t3_thread_organize` (`settle`) as the last call, then post a receipt. If any close or comment failed, report the blocker and leave the thread unsettled.

## 3B. CONTINUE: rebase and summarize

1. **Check for conceptual drift.** Look at base-branch changes since divergence for changed APIs, invariants, or moved or deleted paths. A clean rebase does not prove the code still fits. If the goal holds but the code no longer fits, stop before pushing and name the smallest credible rewrite.
2. **Rebase** onto the freshly fetched base in a disposable worktree if the active one has the user's uncommitted edits. Check intent with `git range-diff`, then push with `--force-with-lease` against the pre-rebase SHA. Checks happen by pushing and letting GitHub CI run. Never run lint, tests or builds on the laptop. With no PR yet, rebase only the clean local branch and leave dirty edits untouched.
3. **Reply** in the ketchup format (section 5).

## 4. Worktree cleanup checks

Before removing any worktree, check all of these:

- **Merge state:** its branch is merged, or its PR is closed by a DROP in this session.
- **Size and age:** note both; a large or recent worktree needs a line in the receipt.
- **Uncommitted work:** if there is any, pause and ask. Never remove it.

## 5. Ketchup reply

The reply is a plain-English summary the user can read in 15 seconds: under 100 words, about 30 words per action item, no commit logs and no diff play-by-play. Include:

- **What this is:** one sentence on the work and why it still matters.
- **Where it is:** the PR or issue link, and the CI and review state (green, red, pending, or none).
- **What changed:** one sentence.
- **What waits on the user:** one or two bullets, or "nothing".
- **Next step:** one concrete action, recommendation first.

## 6. Owner's threads

Before settling any thread the owner started, list every stale thread with its proposed action (DROP or CONTINUE and why), and show the list first. Do not settle the owner's threads without that list being shown to the owner.
