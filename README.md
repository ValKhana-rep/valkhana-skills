# ValKhana approved TStack skill library

The nine skills in `skills/` are copied unchanged from [t3dotgg/tstack](https://github.com/t3dotgg/tstack), commit `11e37a74d0a6868c121cd0910ab2b3bd9873b92a`. Their MIT license is in `LICENSE`. Project-specific ValKhana variants are separate.

Use Node.js 22.20 or later and existing GitHub credentials authorized for this private repository. First compare and back up existing skill directories and lock files. Install into the intended project:

```sh
npx --yes skills@1.9.0 add Hurbur/valkhana-skills@<approved-full-commit> --skill '*' -a codex -a claude-code -y
npx --yes skills@1.9.0 list --json
```

Select only applicable agents; supported identifiers include `opencode`, `antigravity`, and `antigravity-cli`. Project scope is the default; use `-g` only when global scope is intended. The CLI normally links agent directories to a canonical installed copy; use `--copy` if links are unreliable. Do not use `--all`.

Turn off CLI telemetry for every run by setting `DISABLE_TELEMETRY=1` (or `DO_NOT_TRACK=1`) in the environment, for example `DISABLE_TELEMETRY=1 npx --yes skills@1.9.0 ...`. When piping a script over SSH, give `npx` `< /dev/null` so it does not read the script from stdin.

Upstream sources, approved revisions and per-skill tree hashes are in [`SOURCES.md`](SOURCES.md).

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