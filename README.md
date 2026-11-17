# ValKhana approved TStack skill library

The nine skills in `skills/` are copied unchanged from [t3dotgg/tstack](https://github.com/t3dotgg/tstack), commit `11e37a74d0a6868c121cd0910ab2b3bd9873b92a`. Their MIT license is in `LICENSE`. Project-specific ValKhana variants are separate.

Use Node.js 22.20 or later and existing GitHub credentials authorized for this private repository. First compare and back up existing skill directories and lock files. Install into the intended project:

```sh
npx --yes skills@1.9.0 add Hurbur/valkhana-skills@<approved-full-commit> --skill '*' -a codex -a claude-code -y
npx --yes skills@1.9.0 list --json
```

Select only applicable agents; supported identifiers include `opencode`, `antigravity`, and `antigravity-cli`. Project scope is the default; use `-g` only when global scope is intended. The CLI normally links agent directories to a canonical installed copy; use `--copy` if links are unreliable. Do not use `--all`.

For an approved update, compare installed files with the previous approved commit, and save local modifications and the lock file outside the installation. Review the new Git commit and run the same `add` command with its full commit. Do not run an unpinned `skills update`, which follows the source ref. Verify contents and discovery afterward. The CLI can overwrite modified files; automatic merging is not promised.

For rollback, preserve changes made since the update, then reinstall the earlier approved full commit with the same scope and agent flags, or restore the backed-up directories and lock file. Check the result. Lock restoration can overwrite differing files. Do not enable automatic updates.