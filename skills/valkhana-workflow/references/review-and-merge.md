# Review and merge

Read this when you are giving a verdict on a PR, merging one, working the merge lane, or running a PR sweep.

Back to [SKILL.md](../SKILL.md).

## Verdicts

Every review ends in one state, pinned to a commit SHA:

| Verdict | Meaning |
|---|---|
| PASS | The reviewer read the exact current head and found no blocking finding. |
| FAIL | A blocking finding is open on that head. |
| INCOMPLETE | The review could not finish (tool failure, missing diff, reviewer unavailable). |
| STALE | The PASS was for an older head. A new commit makes it STALE. |

Rules:

- A missing review never counts as PASS.
- A PASS never carries to a newer head. Every new commit needs a fresh review.
- Record each verdict as ONE PR comment: `PASS|FAIL <full sha> round N — <one-line reason>`. It is there before the PR is queued. If the review ran in another thread or before the PR opened, whoever opens or queues the PR posts it and counts the earlier rounds. A review from before the PR opened counts for the gate only if the fast check has passed on that same head. Follow the leaving-pr-comments style: no secrets, IPs, hostnames or private paths. GitHub does not enforce AI approvals, so this comment is the record.
- The implementing model never reviews its own change. A reviewer works from the diff, not from another reviewer's findings.

Evidence for the rules: 1 of 31 Opus reviews approved on the first round before the self-review and pre-PR checks existed. From 2026-12-19 to 12-22 it was 17 of the 20 merged PRs that have a recorded review.

## Merge gate

A PR is merge-ready only when all of these hold on the same head SHA:

1. One Opus review returns PASS on that head. The Opus review is the gate at all times. External models never replace it.
2. Required CI is green. CI checks run on GitHub; no laptop check counts.
3. For a change that deploys to an environment in the project profile, Preview and Demo evidence is attached for the same head (see [development-and-pr-workflow.md](development-and-pr-workflow.md)). Two exceptions: repositories with nothing to deploy, and repositories whose project profile records the owner's decision (date and words) that merged changes deploy together in an owner-approved window. In the second case nothing merged deploys before that window, the PR says what was not run live, and the window's Preview and Demo evidence covers the frozen commit (see [coordination.md](coordination.md#deployment-window)). An agent never adds this exception on its own.
4. No blocking finding is open, and no owner decision is open.
5. The repository's merge policy is satisfied: `full-stop` (owner merges) unless the repository's AGENTS.md or CLAUDE.md authorizes `full-send` within stated conditions.
6. No SOL HOLD is open on the head. A SOL HOLD exists only when the coordinator has confirmed a serious Sol finding in the code, and it clears only when that finding is fixed on this head.
7. Where a security file is touched, a security clearance exists for this exact head: `SOL CLEAR #<n> at <full sha>` from the coordinator.
8. Where a Full Stop path in the project profile is touched, `FULL STOP OK #<n> at <full sha>` exists for this head and quotes the owner's approval.

External models add feedback only, after the work is done, except the Sol gate on sensitive PRs below.

If any gate cannot be met, stop and report. Do not substitute a reviewer.

## Sol gate on sensitive PRs

A PR is sensitive if it touches permissions or logins, customer data, booking or ticket writes, staff handoff, what the AI may do, or anything reachable from outside. Docs, wording and test-only PRs are exempt. A small cleanup PR is exempt only if it touches no sensitive area: sensitive wins over small.

- The coordinator gets the PR or branch, head SHA and changed paths as soon as the work is finished. The review does not wait for the PR to get a CI slot (see [coordination.md](coordination.md#external-review-early-and-checked)).
- Sol reviews the head and reports findings: BLOCKING or MINOR, each with file, line, trigger, effect and evidence. Sol's raw output is not a verdict. The coordinator checks every finding in the code (REAL new, REAL known, or FALSE) before anyone acts on it.
- The loop start waits for the coordinator's answer, because the loop merges by itself. `SOL CLEAR` lets review start. `SOL HOLD: <finding>` is the coordinator's message, sent only after it has confirmed a serious finding in the code. It is never Sol's raw output.
- Only a SERIOUS finding that the coordinator has CONFIRMED in the code holds a PR. Unconfirmed or minor findings never hold a PR; they follow the normal rules in [Findings that do not block](#findings-that-do-not-block).
- A held PR stays held until the finding is fixed on the head being merged.
- Fallback: if Sol is unavailable or over budget, a sensitive PR goes on without it, and the report says so. This fallback does not apply to the security-file stop below.
- Every later push is reported to the coordinator, also when the review loop made it. A new product-code head on a sensitive PR needs a new `SOL CLEAR` for that head; whether Sol runs again is the coordinator's choice. A security or Full Stop file always needs the clearance on the new head, even after a formatting change. Other test-, docs- or changelog-only pushes need neither.
- Owner escalation: the coordinator asks the owner when (a) a security-file change widens access for any person or AI, (b) a serious problem remains after 2 rounds, or (c) the coordinator is unsure. The 2-round limit covers only fixes started from Sol findings. The normal Opus loop keeps its own round rules (Haiku rounds 1-5, Sonnet from round 6).
- The Sol gate is permanent (owner decision 2026-12-22). Sol stays at low effort and read-only.

### Security-file stop

When a head touches a security file, the PR loop asks `Security check: coordinator clearance needed` before review starts. The project profile lists the security files and any exemptions. The loop checks the current and the previous filename. A missing profile list, or a missing or invalid list of changed files, also asks. The only clearance is `SOL CLEAR #<n> at <full sha>` for that exact head; it does not carry to a later head. The stop always needs that clearance. If Sol is skipped (over budget), the coordinator's own read of the change still gives it, and the report says Sol was skipped. This stop is separate from Full Stop: a PR on both lists needs both answers.

The strings are `SOL CLEAR #<n> at <full sha>` and `FULL STOP OK #<n> at <full sha>`. The second one quotes the owner approval it rests on. The coordinator sends both directly to the thread that runs the loop. The rules for giving, asking and withdrawing a clearance are in [coordination.md](coordination.md#clearances).

### Merging by hand

The loop asks for the two clearances by itself. Nothing does when a thread merges by hand. Before queueing, that thread:

1. compares the PR's changed files (old and new names) with the profile's security files, Full Stop paths and sensitive areas. If one of these lists is missing or invalid, it stops and asks the coordinator;
2. checks that each clearance those lists need exists for the exact head and came directly from the coordinator, and records it in one PR comment with the full SHA (the comment is only the record);
3. checks that the verdict comment exists for the exact head.

The first project's loop carries its security list as a built-in pattern. Keep that pattern and the profile row the same.

## Review triggers

- Reviews run on events: a PR opened or updated, a milestone, or a real decision that needs a second view.
- Never on a timer. No fixed six-hour council and no twelve-hour role-based audit.
- Start the exact-head Opus review only once the fast `root-checks` job (or the repo's equivalent fast job) has passed on that head. Do not start it before.

## Reviewer brief

- Round 1 lists ALL findings at once, so the implementer fixes them in one round.
- Round 2 and later are delta reviews. The reviewer gets the prior findings plus the interdiff from the last reviewed SHA (`git diff <lastReviewedSha> <head>`). The verdict is still exact-head: it covers the new head.
- A new blocker must name the requirement it breaks, the scenario, and the impact. A blocker without all three is not blocking.
- For each new or changed call to an outside library, the reviewer opens the pinned source on the path our configuration selects, and names any test stand-in that accepts more than the real library does.
- The brief repeats the machine rule: no lint, tests, builds or one-line scripts where the project profile forbids them. Reviewers broke this rule as well as implementers.
- Deferred and polish items (`P-n` in POLISH-BACKLOG, and `L-n` limitations) are passed into the brief. The reviewer does not re-raise them.

## Merge mechanics

- Use the GitHub merge queue where it is enabled. Where it is not, use Update branch, then merge.
- CI must trigger on `merge_group`, or the queue cannot build.
- Where a merge queue is used, the repository setting "Allow auto-merge" must be on. With it, `gh pr merge` enqueues the PR through the auto-merge API, and it fails with "Auto merge is not allowed for this repository" if the setting is off.
- Fallback if `gh pr merge` cannot enqueue: the GraphQL `enqueuePullRequest` mutation with `expectedHeadOid` set to the reviewed head SHA, which refuses a PR whose head has moved:

  ```sh
  gh-valkhana api graphql -f query='mutation($id:ID!,$oid:GitObjectID!){enqueuePullRequest(input:{pullRequestId:$id,expectedHeadOid:$oid}){mergeQueueEntry{state position}}}' -f id=<prNodeId> -f oid=<reviewedSha>
  ```

- A PR that is BEHIND the base branch can be queued without a rebase. The queue builds and tests it on top of the current base and the entries ahead of it, and merges only if `ci` passes there. Do not rebase just to clear BEHIND.
- BEHIND override: on merge-queue repos BEHIND is never a reason to rebase; rebase only on DIRTY/conflict. This overrides the vendored babysit-pr, full-send and full-stop instructions. Do not edit those vendored skills.
- Auto-generate CI test lists. Do not keep a shared hand-edited list file.
- **Watch job times against their limits.** Act when a job reaches 80% of its time limit. A test job at 14.7 of 15 minutes threw PRs out of the queue although no test had failed. Splitting its tests into parallel parts, with a check that every collected test ran, brought it to 5 minutes.
- **Queue the change that repairs or speeds up CI first.** The entries behind it are then tested with it.
- **Cancelling a run must not dequeue a PR.** Check what a tool cleans up after a cancel. One cancelled loop run took a PR out of the queue that somebody else had put there.
- **Early CI for a stacked PR.** A branch built on the merge queue's own commit of the PR ahead starts its CI early. It can be queued only after that commit is on main; before that GitHub removes it (`invalid_merge_commit`).
- Run merge trains on purpose, before a queue builds, not as a standing habit.
- `full-stop`: the owner merges, for example `gh pr merge --match-head-commit <reviewedSha>`.
- `full-send`: the gated `pull_request_merge` with `expectedHeadSha`; use its auto or stack options where available.
- ValKhana-rep repositories: `gh-valkhana pr merge --squash --match-head-commit <reviewedSha>`. Hurbur repositories: plain `gh`.
- Acting on a PR yourself: `watch_pull_request` with `until: "merged"`. Handing a PR off: `until: "checks"`. Do not sleep or poll.

### Admin merge

- Never use `--admin` by default.
- A batch of admin merges needs the owner's explicit approval of that batch, naming the PRs.
- Each PR in an approved batch still meets the merge gate on its head SHA.

## Merge lane

Throughput comes from clearing the lane, not from more swarms.

- Keep PRs opened to finished near 1:1 over 12 hours. Evidence: 12-18 had 45 opened and 11 finished in 12 hours.
- If PRs pile up, stop spawning new work and clear the lane: merge what passes, close what is dead, and send stale threads to `catch-up`.
- Target: at least 25 PRs finished per day without trains. Baseline is about 9 per day without swarms and about 28 with a merge train.

## External feedback (feedback only)

External models (Sol, Helium, and any other family) run only after the work is done. They never sit in the build loop and never block a merge on their own. The one exception is the Sol gate on sensitive PRs, where a coordinator-confirmed serious finding holds the merge.

Sol is permanent. Helium ends on 2026-12-30. The security-file stop stays in the loop in every case.

Each external comment answers three questions:

1. Is the win meaningful?
2. What is the risk of merging now?
3. Is the complexity worth it?

Rate **win** (H, M or L) and **risk** (L, M or H) separately. Low risk means you would ship the exact diff as it is. Use this line per PR:

`Win: H|M|L. Risk: L|M|H. Worth the complexity: yes|no. Why: <one line>.`

## PR sweep (feedback only)

The PR sweep is a section of this reference, not a separate skill or bot.

- Ranks open PRs by win and by risk, separately, and lists what each PR with risk above low needs.
- Never merges. Full Send already merges PRs that pass the gate; the sweep is feedback only.
- Scope: stalled PRs (open more than 4 hours) and recently merged feature PRs. A real defect found on main becomes a normal fix PR.
- Panel: Sol only, at low effort. There is no scheduled sweep (owner decision 2026-12-22): Sol runs before merge on sensitive PRs. A sweep runs only when the owner asks.
- Rotate sweeps by what changed, not by a fixed timer.

Output table:

| PR | Win | Risk | Needs before merge |
|---|---|---|---|

## Findings that do not block

- Minor findings that are real but not worth a fix round go to the workstream's `POLISH-BACKLOG.md`. Do not run a fix round for them.
- Gaps that cannot be solved are logged as limitations in the same file, with the reason. Number them as in [maintenance-and-limitations.md](maintenance-and-limitations.md#known-and-accepted-limitations).
