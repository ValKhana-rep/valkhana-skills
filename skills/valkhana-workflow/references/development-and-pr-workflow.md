# Development and PR workflow

Read this when you are executing the development lifecycle and need to know which native T3 tool or skill each step uses, or what a native T3 tool is for.

Back to [SKILL.md](../SKILL.md).

The mandatory review and merge policy is stated in full in [SKILL.md](../SKILL.md#mandatory-pr-review-and-merge-policy). This file maps it onto tools; it does not restate any skill's procedure. Load each skill through the harness before using it.

## How the lifecycle runs

The orchestrator (Claude Opus 5.5) works in a native T3 thread in the repository's T3 project. It plans, then delegates implementation and review to child agents on the configured providers with `delegate_task`, using isolated worktrees when work runs in parallel or produces a PR. Children follow the TStack skills for PR procedure; GitHub operations go through native T3 PR and CI tools. The orchestrator synthesizes results and does the final verification against the owner's acceptance criteria.

## Step mapping

| # | Step | Tools / skills |
|---|---|---|
| 1 | Receive the owner's requirements | The T3 thread |
| 2 | Identify the actual objective, constraints and acceptance criteria | Repository AGENTS.md / CLAUDE.md; ask the owner only when genuinely blocked |
| 3 | Inspect existing functionality before proposing new implementation | Read the codebase; check the capability inventory in [architecture.md](architecture.md) |
| 4 | Use native capabilities and maintained integrations | Native T3 tools; existing libraries and integrations |
| 5 | Make a proportionate plan | Orchestrator; `council` only for consequential decisions |
| 6 | Delegate suitable work to Sonnet and Hydrogen | `orchestrator_capabilities` (once), then `delegate_task` with medium effort |
| 7 | Escalate complex problems to Sol | `delegate_task` to `codex` / `gpt-6.2-sol` |
| 8 | Use isolated worktrees for parallel implementation | `delegate_task` with `isolation:"worktree"` |
| 9 | Run project-specific deterministic tests | The repository's own test and CI commands, respecting Main concurrency limits |
| 10 | Create or update the PR | `file-pr`; `pull_request_create`; `link_pull_request` |
| 11 | Independent Opus and Sol reviews of the exact current head | Two separate `delegate_task` reviews; `pull_request_read` (`include: ["diff"]`) pinned to the head SHA; `sol-loop` may structure the Sol side; `leaving-pr-comments` for posting findings |
| 12 | Resolve blocking findings | Implementer fixes; `pull_request_respond` / `leaving-pr-comments` for threads |
| 13 | Re-run reviews after head changes | New review delegations on the new head SHA — prior verdicts are void |
| 14 | Verify all required CI checks | `pull_request_read` (`include: ["checks"]`), `ci_logs`, `ci_rerun`; `babysit-pr` + `watch_pull_request` while waiting |
| 15 | Apply the repository's authorized merge policy | `full-stop` (owner merges) or `full-send` (gated `pull_request_merge` with `expectedHeadSha`) |
| 16 | Complete without unrelated work | `unwatch_pull_request`; final report to the owner |

## Review rules (summary)

- Opus and Sol each review independently from the diff, not from each other's findings, on the exact current head SHA.
- The implementing model never reviews its own change.
- Record verdicts as PR comments or thread outputs pinned to the head SHA; GitHub does not enforce the two AI approvals.
- Any new commit voids both verdicts until re-reviewed.
- If a reviewer is unavailable or independence cannot be ensured, the PR stays not-ready; stop and report.

## Native T3 tools

| Tool | Purpose and when |
|---|---|
| `orchestrator_capabilities` | Lists available providers, models and options. Call once per thread before the first `delegate_task`. |
| `delegate_task` | Starts a child agent on a chosen provider/model. Use `isolation:"worktree"` for a separate checkout or PR. |
| `task_status` / `task_cancel` | Inspect or stop a delegate. Do not poll; follow the delegate's `next`. Cancel delegates you no longer need. |
| `pull_request_create` | Opens a PR (and links it to the thread). |
| `pull_request_read` | Reads a PR; `include: ["checks", "body", "threads", "comments", "diff"]` as needed. |
| `pull_request_list` | Lists PRs; also confirms native repository access. |
| `pull_request_review` | Submits a review. Approving takes `expectedHeadSha` pinned to the inspected commit. |
| `pull_request_respond` | Replies to or resolves review threads. |
| `pull_request_merge` | Merges; takes `expectedHeadSha` pinned to the reviewed commit. Only under an authorized merge policy. |
| `ci_logs` / `ci_rerun` | Read failing check logs; rerun checks. |
| `watch_pull_request` / `unwatch_pull_request` | Event-driven PR monitoring. No sleep loops or polling. Unwatch before handing back. |
| `link_pull_request` / `link_pull_requests` | Link PRs the thread created or pushed to. |
| `read_pull_request_guide` / `write_pull_request_guides` | Read or write repository review guides. |

Tool availability can differ per harness and some tools are deferred-loaded; load them before calling. If a tool is unavailable, report it rather than building a replacement.
