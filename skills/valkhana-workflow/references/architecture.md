# Architecture, capabilities and security posture

Read this when you need environment roles, the capability inventory and its evidence classes, the production PR system vs pilot-v6 distinction, or the security and reliability posture.

Back to [SKILL.md](../SKILL.md).

## Environments

| Environment | Responsibility |
|---|---|
| Main AWS VM | Primary remote development, orchestration, implementation, GitHub integration, PR reviews and production workflows. Authoritative remote development environment. T3 runs under the T3 service account as a systemd user service. |
| Windows Desktop | Local development, administration and remote client. Reaches Main via native T3 connectivity (linked environments). |
| Auxiliary AWS VM | Auxiliary compute with limited RAM. Not required for the primary workflow; not required to replicate Main. |

- Mobile access is through T3 Connect.
- Native Stable updates are enabled. Main runs stock T3 v0.1.13 (updated natively); there is no managed T3 policy.
- Environment differences are intentional. Never treat them automatically as missing functionality.
- Infrastructure development was completed on 2026-11-28.

## Capability inventory

Evidence classes:

- **Demonstrated** — exercised during acceptance.
- **Supported** — configured, or covered by policy and skills, but not fully exercised end to end.

| Capability | Status | Evidence | Where |
|---|---|---|---|
| Multi-provider orchestration | Operational | Demonstrated | Claude Code, Codex, Antigravity and OpenCode providers via T3 |
| Parallel agent delegation | Operational | Demonstrated (`delegate_task`) | Main, Desktop |
| Isolated Git worktrees | Available | Demonstrated (`isolation:"worktree"`) | Main, Desktop |
| AI Council | Available | Demonstrated (multiple councils) | `council` skill + delegation |
| Independent Opus and Sol PR reviews | Operational | Demonstrated (final acceptance PR: Opus + Sol approve on exact head) | Main primarily |
| Restricted Claude reviewer (`claude-reviewer-ro`) | Verified | Demonstrated — boundary probe G1 on v0.1.13 passed (exactly 5 tools) | Main only |
| Native GitHub App integration | Operational on Main | Demonstrated (automatic token renewal, native PR reads, check visibility) | Main; access currently scoped to the validation repository — extend per repository |
| Native PR creation and management | Available | Demonstrated | Wherever repository access exists |
| Event-driven PR monitoring (`watch_pull_request`) | Available | Demonstrated | Main, Desktop |
| Automated CI monitoring (`ci_logs`, `ci_rerun`, checks in PR read) | Available | Demonstrated | Main |
| Manual merge through full-stop | Supported and demonstrated | Demonstrated (acceptance PR: Sonnet implementation → Opus + Sol approve → CI green → `READY_FOR_OWNER_MERGE` → owner merge) | Any onboarded repository |
| Conditional autonomous merge through full-send | Supported by policy and skills | **Not independently validated end to end** — never claim otherwise | Only repositories whose policy authorizes it |
| Daily PR reconciliation | Available per configured repository | Demonstrated in the validation repository (deterministic scheduled GitHub Actions report) | Per repository, optional |
| Native Stable updates | Enabled | Demonstrated (Main self-updated to v0.1.13 natively) | All |
| Mobile and remote access | Operational | Demonstrated | T3 Connect, linked environments |
| Multi-project development | Supported | Supported | Main (multiple T3 projects) |

Before proposing anything new, check this table: most needs are already covered.

## Production PR system vs pilot-v6

**Production PR system** — repository-agnostic once access and configuration are established:

- TStack skills (`file-pr`, `babysit-pr`, `full-stop`, `full-send`, `sol-loop`, `council`, `leaving-pr-comments`).
- Native T3 PR and CI tools.
- The existing GitHub App integration.
- Event-driven PR monitoring.
- Independent reviewer capabilities.
- Repository-specific policy instructions (AGENTS.md / CLAUDE.md).
- Deterministic GitHub Actions CI and rulesets.
- Optional daily PR reconciliation report.

**pilot-v6** — an optional durable T3 review workflow on Main (`valkhana-pr-review-pilot`, v6):

- Manually triggered by the owner.
- Its REPO_PROFILE is specific to the validation repository and its CI job.
- Operates within its full-stop validation envelope; terminal output `READY_FOR_OWNER_MERGE`.

Its restrictions (single repository, manual trigger, durable-workflow limitations) do **not** apply to the production system. Do not require a pilot-v6 per repository. Absence of pilot-v6 on an environment or repository does not mean production PR capability is absent.

A repository-specific durable review workflow is optional. Build one only when genuinely needed; it then requires its own versioned REPO_PROFILE, trust-model validation, offline refusal fixtures, and per-project G1/G3.

## Security and reliability posture

### Restricted reviewer

- `claude-reviewer-ro` on Main is a restricted, read-only Claude reviewer instance launched with restricted / strict-MCP flags and a root-owned reviewer settings file.
- Exact 5-tool boundary: `Glob`, `Grep`, `Read`, `ToolSearch`, `mcp__t3-code__t3_submit_output`. The denylist is retained.
- Used by the durable review workflow. Never instruct it to do unrestricted development or merges. Never add tools or permissions to it via skill installation.
- Default development provider instances (for example `claudeAgent`) are separate and unrestricted. Do not infer a global restriction from the reviewer instance.

### Other controls

- Independent reviewer execution.
- The existing GitHub App plus scoped Git credentials (read-only deploy keys for skills-repository access on the VMs).
- Native device approval and pairing protections for remote access.
- Concurrency caps on Main (see [models-and-council.md](models-and-council.md)).
- Telemetry preferences preserved: T3 telemetry off, `DO_NOT_TRACK=1`, Skills CLI `DISABLE_TELEMETRY=1`.
- The Claude CLI version is pinned on Main with its auto-updater disabled, separately from T3 updates.
- Backups: take a normal stopped-service backup before planned T3 updates. Never delete existing backups or evidence. Recover via supported mechanisms.

### Verification gates

- **G1 — reviewer boundary probe.** Required after a T3 version change, a Claude CLI change or a reviewer-configuration change, and before the first pilot-v6 run on that version. One restricted-reviewer probe thread: the init tools must be exactly the 5 allowed tools with one dynamic `t3-code` MCP server, and `ToolSearch` probes must return nothing but `t3_submit_output`. Last pass: v0.1.13 (2026-11-28).
- **G3 — read-only integrity check** of reviewer, workflow and settings hashes and service state. Targeted: after a T3 version change, a Claude CLI change, a reviewer/policy/workflow file change, or suspected drift. Not before every routine run. Keep the pilot-v6 launch stop "no second unrestricted service-account agent running".
- **G2 — fail-closed checks per new T3 version.** Deferred; residual risk acknowledged (open owner decision).

The detailed G1/G3 procedures live in the owner's operational runbook. This skill states only when they are required.
