# Architecture, capabilities and security posture

Read this when you need environment roles, the capability inventory and its evidence classes, the production PR system and the durable PR loop, or the security and reliability posture.

Back to [SKILL.md](../SKILL.md).

## Environments

| Environment | Responsibility |
|---|---|
| Main AWS VM | Primary remote development, orchestration, implementation, GitHub integration, PR reviews and production workflows. T3 runs under the T3 service account as a systemd user service. |
| Windows Desktop (OMEN laptop) | Local development, administration and remote client. Reaches Main through native T3 linked environments. No lint, tests or builds here, unless the project profile records the owner's approval. |
| Hub (i3 Ubuntu server) | Container, site and end-to-end work, and the ACC Preview and Demo deployments. |

- Mobile access is through T3 Connect.
- Native Stable updates are enabled. Main runs the current T3 release, with no managed T3 policy.
- Environment differences are intentional. Never treat them automatically as missing functionality.

## Capability inventory

Evidence classes:

- **Demonstrated**: exercised during acceptance.
- **Supported**: configured, or covered by policy and skills, but not fully exercised end to end.

| Capability | Status | Evidence | Where |
|---|---|---|---|
| Multi-provider orchestration | Operational | Demonstrated | Claude Code, Codex, Antigravity and OpenCode providers via T3 |
| Parallel agent delegation | Operational | Demonstrated (`delegate_task`) | Main, Desktop |
| Isolated Git worktrees | Available | Demonstrated (`isolation:"worktree"`) | Main, Desktop |
| AI Council | Available | Demonstrated (multiple councils) | `council` skill and delegation |
| Exact-head Opus PR review | Operational | Demonstrated | Main, Desktop; Sol 6.2 adds a read-only security review on sensitive PRs |
| Restricted Claude reviewer (`claude-reviewer-ro`) | Verified | Demonstrated: boundary probe G1 passed on 2026-11-28 (exactly 5 tools) | Main only |
| Native GitHub App integration | Operational on Main | Demonstrated (token renewal, native PR reads, check visibility) | Main; extend access per repository |
| Native PR creation and management | Available | Demonstrated | Wherever repository access exists |
| Event-driven PR monitoring (`watch_pull_request`) | Available | Demonstrated | Main, Desktop |
| CI monitoring (`ci_logs`, `ci_rerun`, checks in PR read) | Available | Demonstrated | Main |
| Manual merge through full-stop | Supported and demonstrated | Demonstrated end to end | Any onboarded repository |
| Conditional autonomous merge through full-send | Operational in the first project | Demonstrated through the durable loop and the merge queue since 2026-12-21 | Only repositories whose policy authorizes it |
| Daily PR reconciliation | Available per repository | Demonstrated in the validation repository | Per repository, optional |
| Native Stable updates | Enabled | Demonstrated | All |
| Mobile and remote access | Operational | Demonstrated | T3 Connect, linked environments |
| Multi-project development | Supported | Supported | Main (multiple T3 projects) |

Before proposing anything new, check this table. Most needs are already covered.

## Production PR system and the durable PR loop

**Production PR system.** Repository-agnostic once access and configuration exist: TStack skills, native T3 PR and CI tools, the GitHub App integration, event-driven PR monitoring, the Opus review, repository policy files (AGENTS.md or CLAUDE.md), deterministic CI with rulesets, and an optional daily reconciliation report.

**Durable PR loop.** A T3 workflow (`valkhana-pr-review-pilot`), started by hand for one PR on the machine that coordinates. It checks the exact head, asks for security and Full Stop clearances, runs the Opus review and the fix rounds, and enqueues the merge. It is pinned to the first project: its repository, checkout, job names, protected paths and notify thread are constants. **It cannot run another repository.** The missing loop does not mean missing PR capability: the manual lane has the same gates, and the merging thread applies them by hand ([review-and-merge.md](review-and-merge.md#merging-by-hand)). A second repository gets its own versioned copy or a loop that reads a profile, only when the volume needs it and the owner approves. It then needs trust-model validation, offline refusal fixtures, a smoke test of the stop message, and G1 and G3. The earlier pilot-v6 on Main is retired.

## Security and reliability posture

### Restricted reviewer

- `claude-reviewer-ro` on Main is a read-only Claude reviewer launched with restricted and strict-MCP flags and a root-owned reviewer settings file.
- Exact five-tool boundary: `Glob`, `Grep`, `Read`, `ToolSearch`, `mcp__t3-code__t3_submit_output`.
- Used by the durable review workflow only. Never instruct it to develop or merge. Never add tools or permissions to it through skill installation.
- Default development provider instances are separate and unrestricted. Do not infer a global restriction from the reviewer instance.

### Other controls

- Independent reviewer execution; the implementing model never reviews its own change.
- The existing GitHub App, plus scoped Git credentials. The skills repository is public, so the VMs install it anonymously over HTTPS with no deploy key.
- Native device approval and pairing protections for remote access.
- Concurrency caps on Main (see [models-and-council.md](models-and-council.md)).
- Telemetry off: T3 telemetry off, `DO_NOT_TRACK=1`, and `DISABLE_TELEMETRY=1` for the Skills CLI.
- The Claude CLI is pinned on Main with its auto-updater disabled, separately from T3 updates.
- Backups before planned T3 updates. Never delete existing backups or evidence.

### Verification gates

- **G1, reviewer boundary probe.** Required after a T3 version change, a Claude CLI change or a reviewer-configuration change, and before the first restricted-reviewer run on that version. One restricted-reviewer probe thread: the init tools must be exactly the five allowed tools, and `ToolSearch` probes must return only `t3_submit_output`. Last pass: 2026-11-28.
- **G3, read-only integrity check** of reviewer, workflow and settings hashes and service state. Required after a T3 version change, a Claude CLI change, a reviewer, policy or workflow file change, or suspected drift. Not before every routine run.
- **G2, fail-closed checks per T3 version.** Deferred. Residual risk acknowledged (open owner decision).

The detailed G1 and G3 procedures live in the owner's operational runbook. This skill states only when they are required.
