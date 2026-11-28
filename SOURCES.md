# Approved skill sources

Each entry is a reviewed, unmodified upstream skill folder. The **tree hash** is the Git tree SHA of the folder, which the Skills CLI also records as `skillFolderHash` in its lock file. If the two match, the installed copy is the approved one.

## t3dotgg/tstack

- Upstream: https://github.com/t3dotgg/tstack
- Licence: MIT, Copyright (c) 2026 Theo Browne. The full text is in `LICENSE`.
- Approved upstream commit: `11e37a74d0a6868c121cd0910ab2b3bd9873b92a` (2026-11-11, "feat(council): act on results as they arrive")
- Imported into this repository at commit `6e8f3c71bd228fabab681c6daf923efa01532611` (2026-11-17). Every file was checked byte for byte against upstream on 2026-11-19.

| Skill | Tree hash (`skillFolderHash`) | Extra files |
|---|---|---|
| babysit-pr | `7b4e3e4e0f8b53a1fd049d6a27d5f998395ace52` | `scripts/pr-wait` |
| council | `797e3657df1f2bf919211fce88862dafd3b5eabb` | |
| file-pr | `04b5dff2274053132e131912257c82c4d8141dd0` | |
| full-send | `de21961fbb3f6892ab4ea1fb2b58e0f95debec87` | `agents/openai.yaml` |
| full-stop | `16f14dba1ab91a1f7fbcce387b6b96cdd15fc4f5` | `agents/openai.yaml` |
| leaving-pr-comments | `3905d758fb70b4e660038456f86ac02343a3dedf` | `agents/openai.yaml` |
| modernize | `149f54a0835d2da770b564eb8624f1e3618a33a7` | `agents/openai.yaml` |
| sol-loop | `9d2b1c1b00bf54e1b4e6e6243aec6d39037ce624` | |
| takeover | `54cfa8d25b9a356cc826daa964979e8cdce377ad` | |

## ValKhana-authored

These skills are written in this repository. They are not vendored and have no upstream. The repository CI reads this list.

- `valkhana-workflow` — ValKhana coordination and policy layer; baseline 2026-11-28. Refers to the TStack skills above by name only and copies none of their procedures.

## Not included here

These are deliberately not in this repository:

- **Plugin-managed:** Modern Web Guidance, Anthropic Frontend Design, Scroll Craft and the other Claude Code marketplace plugins. Their own marketplaces keep them updated.
- **Project-local and library-bound:** the Remotion and HyperFrames agent skills, which are pinned per project in each project's `skills-lock.json`.
- **Libraries, not skills:** Three.js and React Three Fiber.
