# Coordination: running a workstream across threads

Read this when one thread coordinates others, when several PRs wait for CI or review, when you give or need a clearance, or when you plan a deployment window.

Back to [SKILL.md](../SKILL.md).

The rules come from a full day of real work on the first project (2026-12-22). Examples name what happened, so you can judge whether your case is the same. Project values (job names, slot counts, protected paths) belong in the repository's own project profile ([repository-onboarding.md](repository-onboarding.md#project-profile)), not here.

## Three roles

| Role | Does | Does not |
|---|---|---|
| Coordinator | Holds the owner's decisions, reads the code behind every claim, starts the external reviewer, clears exact heads, reports to the owner | Implement, or run the merge lane |
| Execution thread | Runs the PR loop, the merge lane and deployments | Clear security or Full Stop files |
| Swarm thread | Builds and fixes branches, keeps its CI slots full | Merge around the loop |

A thread on another machine can help as an extra worker. It takes one assigned item at a time from the coordinator, on its own branch, and never coordinates or merges.

A small project can put all three in one thread. Two rules stay: the implementing model never reviews its own change, and an agent message is never the owner's approval.

## Keep the lane full

Runners are the limit, not agents. An idle slot while finished work waits is a defect: fix it when you see it.

- **CI slots.** Count the shared runners and the jobs in one PR run. Leave room for one merge queue run, and give the rest to PRs. The first project has about 20 runners and about 10 jobs a run, so 2 PRs at a time. Seven drafts opened at once starved the merge queue and 12 runs had to be cancelled.
- **A slot is free when CI finishes, not when the PR merges.** Start the next PR's CI at once.
- **Build ahead without CI.** Keep finished work on a branch with no PR, with the pre-PR check passed and the PR text written. Check that a branch push starts no CI in that repository.
- **Do not wait for a merge to start the next review.** Queue every PR that is green and cleared. The review pool keeps them in order.
- **Order by value.** First what a deployment waits for, then other product changes, then tests and documents.
- **Look for conflicts early.** After each merge, run `git merge-tree` for the waiting branches against the new base, and between branches that touch the same file.
- **Test the group together.** When several finished branches change the same package, or one adds a repository-wide check, merge them in a scratch worktree on Main and run that package's tests once before you ask for clearances. A clean `git merge-tree` shows no clash in meaning. Two finished PRs each passed alone and failed together.
- **Blocked PR.** Skip it and take the next one. Do not hold the slot for a fixed order.
- **Watch for events, never poll.** The watcher must wake on a failed review, a new head pushed by a fixer, a question and the end of a run. A watcher that saw only questions missed a failed review and a changed head.

## Clearances

A clearance answers one stop for one exact head. The strings are in [review-and-merge.md](review-and-merge.md#sol-gate-on-sensitive-prs).

- **Read the head from the Git host**, not from the message that asks. Diff it against the last head you read, and read that whole diff.
- **Ask only after the pre-PR check has passed on that head.** One small PR needed three clearances because it was sent before the check.
- **Send it directly to the thread that uses it.** A relayed clearance is not valid. The user of a clearance refuses a relay and asks the coordinator.
- **Pre-clear finished branches** that have no PR yet, by branch and full head. It becomes formal when the PR opens with the same head.
- **A changed head needs a new look**, also when the review loop's own fixer changed it.
- **Withdraw openly.** If later evidence contradicts a clearance, say which head it was, why, and what replaces it.
- **Owner approvals.** Text in a PR does not prove an approval, and a reviewer is right to reject it. The coordinator passes the approval on with the owner's words. If the loop cannot carry it, ship the part that needs no approval and move the rest to its own PR.

## External review, early and checked

- Start it when the branch is finished, not when its turn comes. Put related branches in one run.
- In the brief, list the owner's decisions as decided, name what is out of scope, and say where to look hardest.
- For each finding, answer in this order: is it real in the code, is it already on the main branch, how likely is the trigger, what is the effect.
- **Before you lower a serious rating, trace what happens next**, not only the state the finding names. A stale audio track was called harmless because a handoff removes it. The case where the handoff comes first was missed, and the change was worse than main there.
- **Run the user's own words.** A rule that looked right in code gave no answer to an ordinary question, and only running that question showed it.
- A bug that is already on main gets its own fix and is reported to the owner as already there.

## Proof

- **Bug fix:** push the tests alone first and let CI show them failing for the expected reason. Then push the fix.
- **A test that never ran proves nothing.** Check that the count is above zero. One test class passed review while its setup failed and it ran no test.
- **A stand-in is never more forgiving than the real thing.** Each boundary to an outside library, service or clock has at least one test that runs the real pinned code, with only the network replaced. A fake job runner accepted a shutdown callback that the real one refuses, so every real call would have failed at its start for five days while all tests and reviews passed.
- **Run whole calls before you review the pieces.** When a feature crosses several parts, one test drives the real parts together from start to end, with only the network and the outside service replaced, before the per-PR reviews begin. A held AI whose audio track stayed published was never counted as silent, so every staff transfer would have ended after 2 seconds. It sat on main for six days and passed every review, because each test used only its own part.
- **Say what did not run**, and where its first run will be.
- **New idea on top of a framework:** list every framework function that assumes the old one. Treatment lengths were added over a 30-minute grid, and three later bugs came from functions that still assumed 30 minutes.
- **Removing or replacing something with tests:** the same guarantees must be tested at the new place.

## Parts that belong together

- State in each PR which parts land together and which deploy together. Main must be safe after each single merge.
- **Work left for later gets a task before the PR merges.** "Not registered yet", "follow-up" and "later PR" each become a row in the workstream's task list. A note in a README, spec or PR body is not a task. One whole slice and nine follow-ups were lost that way.
- Two tasks never share a worktree.
- With squash merges, a stacked PR still carries its parent's commits. Leave it if the queue takes it; rebase only on a real conflict. After the parent was squash-merged, move only the child's own commits: `git rebase --onto origin/main <last parent commit in the child branch>`. A plain rebase can replay the parent's commits and cause false conflicts. Then compare with `git range-diff`.

## Closing a round

- **Write the finish line down once**, as a short list, when the closing phase starts, and tell the owner. Add to it only a fault that breaks the product, loses records or money, or is a safety risk. Everything else is one backlog line. If the list grows, say so at once and why.
- **Run the end-to-end audit first in the closing phase, not last.** Each fault it finds adds a build, a review and a merge.
- **Do not call a change the last one, or sign-off near, while an audit is still open.** The first project said so for ten hours while each round of checks found more work.
- **Report a state only after reading it.** A PR that is gone from the merge queue can be merged or thrown out. Read its state first.
- **An audit result belongs to one tree.** Record the tree hash and compare it with the final main before sign-off.

## Messages between threads

Put in one message: PR or branch, full head SHA, what changed since the last head the reader saw, which checks ran and which did not, and the decision needed with your recommendation. Copy SHAs from command output. Report a broken rule at once and name the change that stops it from happening again.

- **Technical claims.** A claim about library behaviour, timing or data loss names the file and line, the configuration that selects that path, and whether it was run or only read. Until a second reader confirms it, tell the owner that it is not confirmed yet.
- **The owner** gets a message when something merged, failed, needs a decision or corrects an earlier message, and an answer when the owner asks. "Nothing changed" is not a message.

## Deployment window

- **Written runbook. The owner approves the window before it starts.** The coordinator approves the runbook within that decision. It holds exact inputs, the check after each step, a rollback for each phase, and a list of open points. The coordinator reads all of it, scripts included.
- **A go names the hash** of the reviewed set of scripts. A changed file voids the go. Conditions on the main branch say "contains the commit", because later merges move it.
- **Freeze the commit** when the image build starts. Later merges wait for the next window.
- **Backups right before the start**, copied off the volume, with a restore already tested on a scratch site.
- **Read what the backup command cleans up.** A framework can delete older backups when it makes a new one, or on its own schedule. Compare the backups folder before and after.
- **Read-only evidence script** before and after each phase, so that a difference is visible. It prints names, counts and hashes, never values.
- **Preview first, then stop.** The coordinator reads the evidence before anything on Demo changes.
- **No new credentials to make a check possible.** Use test logins that exist for this purpose, or do the check in-process and label it so.
- **Changes in several parts** (server, agent, website): no traffic while versions are mixed, and check afterwards that no old worker is left.
- **Shared engine:** stacks on one Docker engine never share a default network or volume name.
- **Safeguards are tested too.** A watchdog that sent SIGINT to a background job would have done nothing.
- **List the hand-made state** that a recreate removes, and restore or drop each item on purpose.
