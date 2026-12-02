# ValKhana approved TStack skill library

`skills/` holds three kinds of skill. Nine are vendored TStack skills, copied unchanged from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) commit `11e37a74d0a6868c121cd0910ab2b3bd9873b92a` (MIT, in `LICENSE`). Five are vendored design skills, also unchanged and pinned to a commit: `interface-design`, `frontend-design`, `emil-design-eng`, `pick-ui-library` and `scroll-craft`, from four upstreams with their own licences (MIT texts in `third-party/`, Apache-2.0 for `frontend-design` in its own `LICENSE.txt`). The rest are ValKhana-authored: `valkhana-workflow` and `valkhana-design`, the routing skill that decides which design skill or tool applies. Project-specific ValKhana variants are separate.

Vendored design skills are installed per machine, not everywhere. `scroll-craft` goes on the Windows Desktop only, for Codex, OpenCode and Antigravity, and it must not be given a paid-service key. Where a marketplace plugin already provides the same skill (Desktop Claude Code), the plugin is used instead. See [`SOURCES.md`](SOURCES.md) for the details.

Use Node.js 22.20 or later and existing GitHub credentials authorized for this private repository. First compare and back up existing skill directories and lock files. Install into the intended project, naming each skill and each agent:

```sh
npx --yes skills@1.9.0 add Hurbur/valkhana-skills@<approved-full-commit> --skill <name> [--skill <name> ...] -a <agent> [-a <agent> ...] -y
npx --yes skills@1.9.0 list --json
```

Never use `--skill '*'`. It selects every skill folder, which would put `scroll-craft` on machines outside its scope and give Claude Code a second copy of a skill its marketplace plugin already provides. On a machine where the `frontend-design` or `nateherk-design` plugin is installed, leave `-a claude-code` out for `frontend-design` and `scroll-craft`. On Windows install `scroll-craft` with `--copy`: its `scripts/workspace.mjs` exits without doing anything when run through a directory junction.

`skills add` copies only the selected skill folder, so installed copies of MIT-licensed skills do not include the root `LICENSE` or the `third-party/*-LICENSE` files. Installs from this private repository are for internal use on the owner's own machines, from a repository that retains every verbatim notice. Any redistribution of an installed copy must include its matching licence file from `LICENSE` or `third-party/`.

Select only applicable agents; supported identifiers include `opencode`, `antigravity`, and `antigravity-cli`. Project scope is the default; use `-g` only when global scope is intended. The CLI normally links agent directories to a canonical installed copy; use `--copy` if links are unreliable. Do not use `--all`.

Turn off CLI telemetry for every run by setting `DISABLE_TELEMETRY=1` (or `DO_NOT_TRACK=1`) in the environment, for example `DISABLE_TELEMETRY=1 npx --yes skills@1.9.0 ...`. When piping a script over SSH, give `npx` `< /dev/null` so it does not read the script from stdin.

Upstream sources, approved revisions and per-skill tree hashes are in [`SOURCES.md`](SOURCES.md).

## Repository checks

The `Validate skills repository` job in `.github/workflows/skills-ci.yml` runs on every pull request to `main` and on pushes to `main`. It verifies that each vendored skill folder still matches its approved tree hash in `SOURCES.md`, that every skill folder is either vendored or listed as ValKhana-authored, that each `SKILL.md` has valid frontmatter, that relative Markdown links in every ValKhana-authored skill listed in `SOURCES.md` resolve, and that the repository contains no obvious secrets.

The vendored check has two parts. First, every row of the vendored table in `SOURCES.md` must equal the Git tree of its folder at the commit under test, every skill folder must be vendored or ValKhana-authored, no listed folder may be missing, and no name may be both. Second, on pull requests only, the table and the trees are compared with the base the PR merge commit was built on (its first parent; the PR base SHA only if the checked-out commit has a single parent). If any row was added, removed or had its hash changed, or any vendored folder differs from its base hash, the check fails and lists what changed.

The only way past that failure is the `vendored-update` label on the pull request. Adding it is the owner's explicit authorization for a vendored update, addition or removal; the folder and its `SOURCES.md` row change together in one PR and must still agree with each other. The label is only a CI gate: anyone with triage access can apply labels, so the owner's authorization must be confirmed independently before merging, and the mandatory reviews still apply. On pushes to `main` only the first part (self-consistency) runs: base protection is enforced on the pull request, which the required PR ruleset makes the only route into `main`.

**Scanner scope (owner-accepted).** The secret scan is a lightweight guardrail over the final tracked tree using a fixed pattern list. It does not scan intermediate commit history and is not a complete secret scanner. The ruleset allows squash merges only, so PR branch history does not land on `main`. The mandatory Opus and Sol reviews and the required-PR ruleset are the primary controls. Pattern-coverage gaps are tracked as non-blocking improvements.

## Supported agents

| Agent | `-a` | Project path | Global path (`-g`) |
|---|---|---|---|
| Claude Code | `claude-code` | `.claude/skills/` | `~/.claude/skills/` (linked to `~/.agents/skills/`) |
| Codex | `codex` | `.agents/skills/` | `~/.agents/skills/` |
| OpenCode | `opencode` | `.agents/skills/` | `~/.config/opencode/skills/` |
| Antigravity | `antigravity`, `antigravity-cli` | `.agents/skills/` | `~/.gemini/config/skills/` |

T3 Code is not a separate skill runtime. It runs these agents, which read their own skill folders.

## Checking for updates

`skills check` compares against the pinned ref, so a commit-pinned install always reports "up to date". To find out whether an approved skill changed, compare its `skillFolderHash` in `~/.agents/.skill-lock.json` (global) or `skills-lock.json` (project) with its folder's tree hash on `main`:

```sh
gh api "repos/Hurbur/valkhana-skills/git/trees/main?recursive=1" --jq '.tree[] | select(.path=="skills/<name>") | .sha'
```

If the hashes match, the skill hasn't changed. On Windows, Git may check files out with CRLF line endings. The lock hash still matches; only a raw file checksum differs.

## Updating

For an approved update, compare installed files with the previous approved commit, and save local modifications and the lock file outside the installation. Review the new Git commit and run the same `add` command with its full commit. Do not run an unpinned `skills update`, which follows the source ref. Verify contents and discovery afterward. The CLI can overwrite modified files; automatic merging is not promised.

For rollback, preserve changes made since the update, then reinstall the earlier approved full commit with the same scope and agent flags, or restore the backed-up directories and lock file. Check the result. Lock restoration can overwrite differing files. Do not enable automatic updates.

### Installing on a VM service account

On a VM, run the CLI as the T3 service account, with that account's `HOME`, a read-only deploy key and no broad login:

```sh
unset GITHUB_TOKEN GH_TOKEN
export DISABLE_TELEMETRY=1 DO_NOT_TRACK=1 GIT_TERMINAL_PROMPT=0 GIT_CONFIG_GLOBAL=/dev/null
export GH_CONFIG_DIR="$(mktemp -d)"
export GIT_SSH_COMMAND="ssh -i $HOME/.ssh/<read-only-deploy-key> -o IdentitiesOnly=yes -o BatchMode=yes"
npx --yes skills@1.9.0 add "git@github.com:Hurbur/valkhana-skills.git#<full-commit>" --skill <name> -g -a <agent> -y
```

Use the `owner/repo@<commit>` source form instead if the CLI version in use supports it for SSH sources. When piping the commands to the VM over SSH, add `< /dev/null` so nothing waits on stdin. Verify with `npx --yes skills@1.9.0 list -g --json` under the same account.
