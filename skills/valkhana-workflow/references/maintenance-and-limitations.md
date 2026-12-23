# Maintenance, limitations, metrics and skill distribution

Read this when you are updating T3, the Claude CLI or skills, recovering from a failed update, deciding which verification an update triggers, checking a limitation or retired item, or reading the weekly metrics.

Back to [SKILL.md](../SKILL.md).

## T3 updates

- T3 uses its native Stable updater. Windows Desktop has native update controls.
- Remote Linux servers update through the native client or CLI. Do not assume they poll for updates on their own.
- Before a planned update, take a normal stopped-service backup.
- Afterwards, run the verification the update triggers (see the table below).
- On a failed update, use supported recovery: restore the backup or the prior runtime version.
- Never make the newest release a prerequisite for unrelated product work.

## Claude CLI

- The Claude CLI on Main is pinned with its auto-updater disabled, separately from T3 update settings.
- A CLI change is a deliberate, owner-approved step, followed by G1 and G3 (see [architecture.md](architecture.md#verification-gates)).

## Verification triggers

| Event | Required |
|---|---|
| T3 version change | G1, G3 |
| Claude CLI change | G1, G3 |
| Reviewer configuration change | G1, G3 |
| Reviewer, policy or workflow file change | G3 |
| Suspected drift | G3 |
| First restricted-reviewer run on a new version | G1, if not already done for that version |
| Routine development | Nothing extra |

## Backups and recovery

- Never delete existing backups or evidence.
- Recover only through supported mechanisms: backup restore, the prior runtime version, or reinstalling an approved skill commit.

## Retired: do not resurrect

The Wave 17 custom update framework, Policy A, pilot-v6 on Main, the pinned root-owned reviewer binary, pilot-v7 and pilot-v7r2, pilot-v7-reconciler, `codex-reviewer-ro`, Monitor C and codex-monitor are retired. Updates use the native mechanisms above. Do not revive, rebuild or depend on them.

## Metrics (weekly, against baseline)

| Metric | Baseline | Target |
|---|---|---|
| PRs finished per day | About 9 without swarms; about 28 with a merge train | At least 25 without trains |
| PRs opened to finished in 12 hours | 45 to 11 (12-18) | Near 1:1 |
| First-round Opus approval | 1 of 31 | At least 1 in 3 |
| Claude 5-hour limit hits | 5 in 3 days | 0 |
| Open to merge time | Median 1.5 to 2.4 hours | Under 1.5 hours, no queue |
| Idle CI slot while finished work waits | Not measured | 0 |
| Runs cancelled because too many PRs started at once | 27 of 66 PR runs on 12-21 and 12-22, some of them normal superseded runs | Only superseded runs |

Measured 2026-12-19 to 12-22 (23 merged PRs in the first project): first-round approval 17 of the 20 that have a recorded review, median open to merge 1.3 hours, about 28 minutes per successful merge queue run.

Review these weekly. If opened:finished drifts above 1:1, stop spawning new work and clear the merge lane first (see [review-and-merge.md](review-and-merge.md#merge-lane)).

## Known and accepted limitations

| Limitation | Disposition |
|---|---|
| GitHub does not enforce AI approvals | Record each verdict as a PR comment pinned to the head SHA |
| Durable workflows lack automatic PR synchronization and supersession | Await native upstream improvements |
| G2 fail-closed verification is deferred | Acknowledge the residual security risk |
| New repositories need initial configuration | Accept as ordinary onboarding |
| The durable PR loop works for one repository only | Use the manual lane elsewhere; see [architecture.md](architecture.md#production-pr-system-and-the-durable-pr-loop) |
| The Main pre-PR script is written for the first project | Each repository needs its own command that mirrors its fast CI job |
| Skill discovery behavior differs between harnesses | Use supported discovery and explicit invocation where needed |
| Helium ends on 2026-12-30 (owner decision 2026-12-23); Astra and Hydrogen are not active | The build loop stays Claude-only; see [models-and-council.md](models-and-council.md#out-of-service-and-when-it-returns) |
| The review loop cannot verify that a clearance text came from the coordinator | The execution thread accepts it only as a direct message; see [coordination.md](coordination.md#clearances) |

Accepted limitations are not reopened for infrastructure work. Limitations found in a workstream are logged as `L-n` in its `POLISH-BACKLOG.md`. Parallel branches pick the same next number, so a new entry carries its slice or branch: `L-<slice>-<n>`, for example `L-F2-1`. Existing numbers stay.

## Skill distribution and updates

- Source: the public repository `ValKhana-rep/valkhana-skills` (install source since 2026-12-19). The private original `Hurbur/valkhana-skills` is kept as a backup and is not synced. Approved revisions are pinned full commit SHAs.
- Tool: the Vercel Skills CLI, pinned at `skills@1.9.0`, with telemetry off (`DISABLE_TELEMETRY=1 DO_NOT_TRACK=1`).
- Install or update one skill globally:

  ```sh
  DISABLE_TELEMETRY=1 DO_NOT_TRACK=1 npx --yes skills@1.9.0 add ValKhana-rep/valkhana-skills@<approved-full-commit> --skill valkhana-workflow -g -a <agent> [-a <agent> ...] -y
  ```

  Agent ids: `claude-code`, `codex`, `opencode`, `antigravity`.
- Verify: `npx --yes skills@1.9.0 list -g --json`.
- Never run an unpinned `skills update`. `skills check` reports up to date for pinned installs; compare the lockfile `skillFolderHash` and `commit` with the repository instead (the repository README explains how).
- On the VMs, run the CLI as the T3 service account with an isolated Git and gh configuration and no credentials (the repository is public), as the repository README describes under "Installing on a VM service account".
- Update flow: change the skill in a PR in `ValKhana-rep/valkhana-skills`. Vendored changes also need the `vendored-update` label. Then one exact-head Opus review, green CI, and merge under the gate. Then reinstall the new pinned commit on each environment and agent, and verify discovery.
- No auto-sync, cron jobs, daemons or scripts. Installing once does not keep machines synchronized.
- If a skill is missing, restore it from the approved pinned commit. Do not upgrade unrelated skills.
