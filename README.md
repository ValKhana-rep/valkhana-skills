# ValKhana skills: approved workflow and design skill library

`skills/` holds four kinds of skill. Nine are vendored TStack skills, copied from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) commit `b4260d887cf22bd26617cdf86847138577d46414`, unchanged apart from an added `LICENSE` notice file in each folder (MIT, the root `LICENSE`, which applies to this vendored content only). Five are vendored design skills, pinned to a commit and byte-identical to upstream apart from the two documented adaptations in `SOURCES.md` (a `LICENSE` file in four folders; `disable-model-invocation: true` removed from `pick-ui-library`): `interface-design`, `frontend-design`, `emil-design-eng`, `pick-ui-library` and `scroll-craft`, from four upstreams with their own licences (MIT texts in `third-party/`, Apache-2.0 for `frontend-design` in its own `LICENSE.txt`). `catch-up` is an adapted TStack skill: rewritten for ValKhana from the same commit, with the MIT `LICENSE` kept, and not byte-identical to upstream (see `SOURCES.md`). Six more are adapted the same way from PStack (MIT, Copyright (c) 2026 Lauren Tan, cursor/plugins at `6e5454d3122958dd6a90e7299668a37cf2440ec3`, and `blast-radius` at `0e62c9820c8b4a4b755e5fd3d7942635298fdd4d`): `correct`, `create-verification-skill`, `why`, `in-your-own-words`, `benchmark-checklist` and `blast-radius`. Each has its `LICENSE` and a header that lists its changes. The rest are ValKhana-authored and proprietary (publicly visible, no licence granted): `valkhana-workflow` and `valkhana-design`, the routing skill that decides which design skill or tool applies. They are proprietary, all rights reserved by the ValKhana repository owner (GitHub: Hurbur), for the owner's own machines and projects, with no open-source licence granted; each carries an `OWNERSHIP.md` notice. Project-specific ValKhana variants are separate.

Vendored design skills are installed per machine, not everywhere. `scroll-craft` goes on the Windows Desktop only, for Codex, OpenCode and Antigravity, and it must not be given a paid-service key. Where a marketplace plugin already provides the same skill (Desktop Claude Code), the plugin is used instead. See [`SOURCES.md`](SOURCES.md) for the details.

**Where this is installed (actual state, design ecosystem):** Windows Desktop and the Main VM. Hub: the design skills are not installed there, and Hub is outside the current design deployment scope. The earlier distribution of the workflow skills (the TStack skills and `valkhana-workflow`) to other machines is recorded separately; this repository does not change or confirm it. `scroll-craft` is distributed to the Windows Desktop only (Codex, OpenCode, Antigravity; Claude Code uses the marketplace plugin). Main has no Antigravity CLI. Design libraries and rendering tools are project-local, never global. Free and local use only; no paid APIs. Everything Claude Code (ECC) is retired; see [`SOURCES.md`](SOURCES.md).

Use Node.js 22.20 or later. The repository is public, so no GitHub credentials are needed to install. First compare and back up existing skill directories and lock files. Install into the intended project, naming each skill and each agent:


```sh
npx --yes skills@1.9.0 add ValKhana-rep/valkhana-skills@<approved-full-commit> --skill <name> [--skill <name> ...] -a <agent> [-a <agent> ...] -y
npx --yes skills@1.9.0 list --json
```

Never use `--skill '*'`. It selects every skill folder, which would put `scroll-craft` on machines outside its scope and give Claude Code a second copy of a skill its marketplace plugin already provides. On a machine where the `frontend-design` or `nateherk-design` plugin is installed, leave `-a claude-code` out for `frontend-design` and `scroll-craft`. On Windows install `scroll-craft` with `--copy`: its `scripts/workspace.mjs` exits without doing anything when run through a directory junction.

**Licences.** `skills add` copies only the selected skill folder, so the MIT design skills (`interface-design`, `emil-design-eng`, `pick-ui-library`, `scroll-craft`) carry their upstream `LICENSE` in their own folders, and `frontend-design` carries `LICENSE.txt`. Each TStack folder likewise carries the root `LICENSE` as `skills/<name>/LICENSE` (the only change to the upstream skill); `skills/valkhana-workflow/references/third-party-notices.md` repeats it. The MIT text requires the notice in all copies or substantial portions of the software. The root `LICENSE` covers the vendored TStack content only. `valkhana-workflow` and `valkhana-design` are proprietary (publicly visible, all rights reserved, no open-source licence granted; see the `OWNERSHIP.md` in each).

Select only applicable agents; supported identifiers include `opencode`, `antigravity`, and `antigravity-cli`. Project scope is the default; use `-g` only when global scope is intended. The CLI normally links agent directories to a canonical installed copy; use `--copy` if links are unreliable. Do not use `--all`.

**Antigravity on Windows** registers only real folders, not links, so install for it with `--copy`, using the same pinned-commit command form:

```sh
npx --yes skills@1.9.0 add ValKhana-rep/valkhana-skills@<approved-full-commit> --skill <name> [--skill <name> ...] -a antigravity --copy -y
```

Copies are not updated in place: reinstall them on every update. Other harnesses keep the CLI's default linked install, which is updated in one place.

Turn off CLI telemetry for every run by setting `DISABLE_TELEMETRY=1` (or `DO_NOT_TRACK=1`) in the environment, for example `DISABLE_TELEMETRY=1 npx --yes skills@1.9.0 ...`. When piping a script over SSH, give `npx` `< /dev/null` so it does not read the script from stdin.

Upstream sources, approved revisions and per-skill tree hashes are in [`SOURCES.md`](SOURCES.md).

## Acceptance status (2026-12-02)

- The design ecosystem is deployed and verified on the Windows Desktop and on Main for Claude Code, and on the Desktop for Antigravity.
- Codex invocation verification is a separate outstanding acceptance item (a usage limit blocked it at the time).
- OpenCode verification is optional and non-blocking: it was verified only with a free model; default-model sign-in was not verified.
- Hub is outside the current design deployment scope.
- ECC is retired entirely; see [`SOURCES.md`](SOURCES.md).
- Accepted limitations of the validation labs: dashboard checks ran in Chromium only, with no real screen-reader test; the `scroll-craft` lab page has a briefly empty text band at transitions.

## Repository checks

The `Validate skills repository` job in `.github/workflows/skills-ci.yml` runs on every pull request to `main` and on pushes to `main`. It verifies that each vendored skill folder still matches its approved tree hash in `SOURCES.md`, that every skill folder is either vendored or listed as ValKhana-authored, that each `SKILL.md` has valid frontmatter, that the four adapted design skills and the nine TStack skills equal their recorded upstream trees apart from the documented adaptations and that their `LICENSE` equals the file in `third-party/` (the root `LICENSE` for TStack), that `catch-up` (an adapted TStack skill) has a `LICENSE` equal to the root `LICENSE`, that the five adapted PStack skills (`correct`, `create-verification-skill`, `why`, `in-your-own-words`, `benchmark-checklist`) have a `LICENSE` equal to `third-party/pstack-LICENSE`, that these adapted skills' content is not compared with upstream, that relative Markdown links in every ValKhana-authored skill listed in `SOURCES.md` resolve (and that each listed skill has a folder), and that the repository contains no obvious secrets.

The vendored check has two parts. First, every row of the vendored table in `SOURCES.md` must equal the Git tree of its folder at the commit under test, every skill folder must be vendored or ValKhana-authored, no listed folder may be missing, and no name may be both. Second, on pull requests only, the table and the trees are compared with the base the PR merge commit was built on (its first parent; the PR base SHA only if the checked-out commit has a single parent). If any row was added, removed or had its hash changed, or any vendored folder differs from its base hash, the check fails and lists what changed.

The only way past that failure is the `vendored-update` label on the pull request. Adding it is the owner's explicit authorization for a vendored update, addition or removal; the folder and its `SOURCES.md` row change together in one PR and must still agree with each other. The label is only a CI gate: anyone with triage access can apply labels, so the owner's authorization must be confirmed independently before merging, and the mandatory reviews still apply. On pushes to `main` only the first part (self-consistency) runs: base protection is enforced on the pull request, which the required PR ruleset makes the only route into `main`.

**Scanner scope (owner-accepted).** The secret scan is a lightweight guardrail over the final tracked tree using a fixed pattern list. It does not scan intermediate commit history and is not a complete secret scanner. The ruleset allows squash merges only, so PR branch history does not land on `main`. The exact-head Opus review gate and the required-PR ruleset are the primary controls. Pattern-coverage gaps are tracked as non-blocking improvements.

## Supported agents

| Agent | `-a` | Project path | Global path (`-g`) |
|---|---|---|---|
| Claude Code | `claude-code` | `.claude/skills/` | `~/.claude/skills/` (linked to `~/.agents/skills/`) |
| Codex | `codex` | `.agents/skills/` | `~/.agents/skills/` |
| OpenCode | `opencode` | `.agents/skills/` | `~/.config/opencode/skills/` |
| Antigravity | `antigravity`, `antigravity-cli` | `.agents/skills/` | `~/.gemini/config/skills/` |

T3 Code is not a separate skill runtime. It runs these agents, which read their own skill folders.

## Checking for updates

`skills check` compares against the pinned ref, so it does not report a newer approved commit for a commit-pinned install. To find out whether an approved skill changed, compare its `skillFolderHash` in `~/.agents/.skill-lock.json` (global) with its folder's tree hash on `main` (a project `skills-lock.json` stores a SHA-256 `computedHash`, not a tree hash; there, compare the installed files with the repository at the pinned commit):

```sh
gh api "repos/ValKhana-rep/valkhana-skills/git/trees/main?recursive=1" --jq '.tree[] | select(.path=="skills/<name>") | .sha'
```

If the hashes match, the approved source for that skill hasn't changed. The lock entry identifies the source; it does not prove the installed bytes, so compare the installed files with the repository at the pinned commit when the contents matter. On Windows, Git may check files out with CRLF line endings. The lock hash still matches; only a raw file checksum differs.

## Updating

For an approved update, compare installed files with the previous approved commit, and save local modifications and the lock file outside the installation. Review the new Git commit and run the same `add` command with its full commit. Do not run an unpinned `skills update`, which follows the source ref. Verify contents and discovery afterward. The CLI can overwrite modified files; automatic merging is not promised.

For rollback, preserve changes made since the update, then reinstall the earlier approved full commit (a notice-bearing one; see below) with the same scope and agent flags, or restore the backed-up directories and lock file. Check the result. Lock restoration can overwrite differing files. Do not enable automatic updates.

**Notice-bearing commits only.** Install, update and roll back only from a commit whose skill folder contains its licence file. Commits before the notices were added are no longer approved install sources: for the MIT design skills that is `5e58cb3f` and earlier; for the TStack skills it is every commit before the one that added `skills/<name>/LICENSE`. The 2026-12-19 resync changed the TStack skill content, so an older notice-bearing commit is not equivalent to the current pin. Use the commit pinned in `SOURCES.md`. Before using a backup directory taken from a pre-notice install, add the matching licence file to every copy first (each agent's folder, including each `--copy` install; the root `LICENSE` for a TStack skill, the matching `third-party/*-LICENSE` for a design skill) and check each copy; do not put a copy into service without it.

### Installing on a VM service account

On a VM, run the CLI as the T3 service account, with that account's `HOME` and no login at all. The repository is public, so an anonymous HTTPS fetch is enough and no deploy key or token is needed:

```sh
unset GITHUB_TOKEN GH_TOKEN
export DISABLE_TELEMETRY=1 DO_NOT_TRACK=1 GIT_TERMINAL_PROMPT=0 GIT_CONFIG_GLOBAL=/dev/null
export GH_CONFIG_DIR="$(mktemp -d)"
npx --yes skills@1.9.0 add ValKhana-rep/valkhana-skills@<full-commit> --skill <name> -g -a <agent> -y
```

The `https://github.com/ValKhana-rep/valkhana-skills.git#<full-commit>` source form also works. When piping the commands to the VM over SSH, add `< /dev/null` so nothing waits on stdin. Verify with `npx --yes skills@1.9.0 list -g --json` under the same account.
