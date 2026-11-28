# Maintenance, limitations and skill distribution

Read this when you are updating T3, the Claude CLI or skills, recovering from a failed update, deciding which verification an update triggers, or checking whether a limitation is already accepted.

Back to [SKILL.md](../SKILL.md).

## T3 updates

- T3 uses its native Stable updater.
- Windows Desktop: native update discovery and install controls.
- Remote Linux servers: native client-initiated or CLI updates. Do not assume they poll for updates independently.
- Before a planned update, take a normal stopped-service backup.
- Afterwards, run proportionate verification: G1 and G3 as triggered (see [architecture.md](architecture.md#verification-gates)).
- Failed update: use supported recovery — restore the backup or the prior runtime version.
- Never make installing the newest release a prerequisite for unrelated product work.

## Claude CLI

- The Claude CLI version on Main is pinned with its auto-updater disabled, separately from T3 update settings.
- A CLI change is a deliberate, owner-approved step, followed by G1 and G3.

## Verification triggers

| Event | Required |
|---|---|
| T3 version change | G1, G3 |
| Claude CLI change | G1, G3 |
| Reviewer configuration change | G1, G3 |
| Reviewer, policy or workflow file change | G3 |
| Suspected drift | G3 |
| First pilot-v6 run on a new version | G1 (if not already done for that version) |
| Routine development or routine pilot-v6 run | Nothing extra |

## Backups and recovery

- Never delete existing backups or evidence.
- Recover only through supported mechanisms (backup restore, prior runtime version, reinstalling an approved skill commit).

## Retired — do not resurrect

The Wave 17 custom update framework, Policy A, the pinned root-owned reviewer binary, pilot-v7 / pilot-v7r2, pilot-v7-reconciler, `codex-reviewer-ro`, Monitor C and codex-monitor are retired. Updates use the native mechanisms above.

## Known and accepted limitations

| Limitation | Disposition |
|---|---|
| GitHub does not independently enforce both AI approvals | Retain the mandatory workflow and repository policy enforcement |
| Durable workflows lack automatic PR synchronization and supersession | Await native upstream improvements |
| G2 fail-closed verification remains deferred | Acknowledge the residual security risk |
| The Auxiliary AWS VM has limited RAM | Do not replicate unnecessary infrastructure |
| New repositories require initial configuration | Accept as ordinary onboarding |
| The full autonomous merge path has not completed the same acceptance exercise as full-stop | Do not misrepresent its validation status |
| Skill discovery behavior may differ between harnesses | Use supported discovery and explicit invocation where needed |

These are accepted. Do not reopen infrastructure to address them.

## Skill distribution and updates

- Source: the private repository `Hurbur/valkhana-skills`. Approved revisions are pinned full commit SHAs.
- Tool: the Vercel Skills CLI, pinned at `skills@1.9.0` via `npx`, with telemetry off (`DISABLE_TELEMETRY=1 DO_NOT_TRACK=1`).
- Install or update one skill globally:

  ```sh
  DISABLE_TELEMETRY=1 DO_NOT_TRACK=1 npx --yes skills@1.9.0 add Hurbur/valkhana-skills@<approved-full-commit> --skill valkhana-workflow -g -a <agent> [-a <agent> ...] -y
  ```

  Agent ids: `claude-code`, `codex`, `opencode`, `antigravity`.
- Verify: `npx --yes skills@1.9.0 list -g --json`.
- Never run an unpinned `skills update`. `skills check` always reports up to date for pinned installs; compare the lockfile `skillFolderHash` / `commit` with the repository instead (the repository README explains how).
- On the VMs, run the CLI as the T3 service account with that account's read-only deploy-key SSH identity and an isolated Git/gh configuration (no broad login), as described in the repository README section "Installing on a VM service account".
- Update flow: change the skill in a PR in `Hurbur/valkhana-skills` → mandatory Opus + Sol reviews + CI → merge → reinstall the new pinned commit on each environment and agent → verify discovery.
- No auto-sync, cron jobs, daemons or scripts. Installing once does not keep machines synchronized.
- If a skill is missing, restore it from the approved pinned commit; do not upgrade unrelated skills.
