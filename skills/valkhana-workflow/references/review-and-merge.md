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
- Record the verdict as a PR comment or thread output that names the head SHA. GitHub does not enforce AI approvals.
- The implementing model never reviews its own change. A reviewer works from the diff, not from another reviewer's findings.

Evidence for the rules: 1 of 31 Opus PR reviews approved on the first round. The target is at least 1 in 3.

## Merge gate

A PR is merge-ready only when all of these hold on the same head SHA:

1. One Opus review returns PASS on that head (the Claude-only rule, in force until external models return).
2. Required CI is green. CI checks run on GitHub; no laptop check counts.
3. For a change that deploys to the Hub, Preview and Demo evidence is attached for the same head (see [development-and-pr-workflow.md](development-and-pr-workflow.md)). Repositories with nothing to deploy, such as this skills repository, skip this item.
4. No blocking finding is open, and no owner decision is open.
5. The repository's merge policy is satisfied: `full-stop` (owner merges) unless the repository's AGENTS.md or CLAUDE.md authorizes `full-send` within stated conditions.

Once Codex and Antigravity return on 2026-12-23, the Opus review stays the gate. External models add feedback only, after the work is done.

If any gate cannot be met, stop and report. Do not substitute a reviewer.

## Review triggers

- Reviews run on events: a PR opened or updated, a milestone, or a real decision that needs a second view.
- Never on a timer. No fixed six-hour council and no twelve-hour role-based audit.

## Merge mechanics

- Use the GitHub merge queue where it is enabled. Where it is not, use Update branch, then merge.
- CI must trigger on `merge_group`, or the queue cannot build.
- The repository setting "Allow auto-merge" must be on. With a merge queue, `gh pr merge` enqueues the PR through the auto-merge API and fails with "Auto merge is not allowed for this repository" if the setting is off.
- Fallback if `gh pr merge` cannot enqueue: the GraphQL `enqueuePullRequest` mutation with `expectedHeadOid` set to the reviewed head SHA, which refuses a PR whose head has moved:

  ```sh
  gh-valkhana api graphql -f query='mutation($id:ID!,$oid:GitObjectID!){enqueuePullRequest(input:{pullRequestId:$id,expectedHeadOid:$oid}){mergeQueueEntry{state position}}}' -f id=<prNodeId> -f oid=<reviewedSha>
  ```

- A PR that is BEHIND the base branch can be queued without a rebase. The queue builds and tests it on top of the current base and the entries ahead of it, and merges only if `ci` passes there. Do not rebase just to clear BEHIND.
- Auto-generate CI test lists. Do not keep a shared hand-edited list file.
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

External models (Sol, Gemini, and any other family) run only after the work is done. They never sit in the build loop and never block a merge.

Each external comment answers three questions:

1. Is the win meaningful?
2. What is the risk of merging now?
3. Is the complexity worth it?

Rate **win** (H, M or L) and **risk** (L, M or H) separately. Low risk means you would ship the exact diff as it is. Use this line per PR:

`Win: H|M|L. Risk: L|M|H. Worth the complexity: yes|no. Why: <one line>.`

## PR sweep (feedback only)

The PR sweep is a section of this reference, not a separate skill or bot.

- Ranks open PRs by win and by risk, separately, and lists what each PR with risk above low needs.
- Auto-merges only PRs where the panel is unanimous low-risk and the PR already meets the merge gate.
- Panel: Opus only while the rule is Claude-only. From 2026-12-23: Opus plus Sol plus Gemini.
- Runs 2-3 times a week, and whenever the queue changes. Rotate sweeps by what changed, not by a fixed timer.

Output table:

| PR | Win | Risk | Needs before merge |
|---|---|---|---|

## Findings that do not block

- Minor findings that are real but not worth a fix round go to the workstream's `POLISH-BACKLOG.md`. Do not run a fix round for them.
- Gaps that cannot be solved are logged as limitations `L-n` in the same file, with the reason.
