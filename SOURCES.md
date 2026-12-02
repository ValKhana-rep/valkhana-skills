# Approved skill sources

Each vendored entry is a reviewed upstream skill folder, pinned to an approved upstream commit. It is byte-identical to upstream except for the documented adaptations of four design skills (see "ValKhana adaptations to vendored skills"). The **tree hash** is the Git tree SHA of the folder, which the Skills CLI records as `skillFolderHash` in the global lock file (`~/.agents/.skill-lock.json`). If the two match, the installed copy came from the approved tree. A project `skills-lock.json` written by `skills@1.9.0` stores a SHA-256 `computedHash` instead, which is not a Git tree hash; there, compare the installed files with the repository at the pinned commit.

## t3dotgg/tstack

- Upstream: https://github.com/t3dotgg/tstack
- Licence: MIT, Copyright (c) 2026 Theo Browne. The full text is in `LICENSE` and, for installed copies, in `skills/valkhana-workflow/references/third-party-notices.md`. The TStack folders themselves are unmodified and carry no licence file.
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

## Dammyjay93/interface-design

- Upstream: https://github.com/Dammyjay93/interface-design
- Licence: MIT, Copyright (c) 2026 Damola Akinleye. The full text is in `third-party/interface-design-LICENSE` and in `skills/interface-design/LICENSE`.
- Approved upstream commit: `2f9be3206855bcb2d1d0af262c8bae25cba6658d` (2026-06-20, "Refresh plugin tags to match new focus")
- Upstream folder: `.claude/skills/interface-design`

| Skill | Tree hash (`skillFolderHash`) | Extra files |
|---|---|---|
| interface-design | `ef7809db0c58ae6c44a1354893f7b5fd9b1bbf56` | `agents/openai.yaml`, `LICENSE` (added) |

## anthropics/skills

- Upstream: https://github.com/anthropics/skills
- Licence: Apache-2.0. The licence text ships inside the skill folder as `skills/frontend-design/LICENSE.txt`, unmodified. The upstream repository root has no licence file; its root `THIRD_PARTY_NOTICES.md` lists components of other skills in that repository (not `frontend-design`) and is not reproduced here.
- Approved upstream commit: `6e83444ffacecd38b93d1be8381967de84a427f6` (2026-12-01, "Update claude-api skill: Claude Fable 5.2, API version 2026-10-21, and new guides (#2327)"). It was the upstream HEAD when pinned, and its folder tree equals the tree below.
- Upstream folder: `skills/frontend-design`
- Plugin equivalence: the `frontend-design` 1.1.1 marketplace plugin ships a skill folder with the same tree (`d79e2a5bb4df4a386c2adcdd9ab8709bba28c3f6`). On a machine where that plugin is installed (Desktop Claude Code), the vendored copy is not installed for Claude Code, to avoid a duplicate skill.

| Skill | Tree hash (`skillFolderHash`) | Extra files |
|---|---|---|
| frontend-design | `d79e2a5bb4df4a386c2adcdd9ab8709bba28c3f6` | `LICENSE.txt` |

## emilkowalski/skills

- Upstream: https://github.com/emilkowalski/skills
- Licence: MIT, Copyright (c) 2026 Emil Kowalski. The full text is in `third-party/emilkowalski-skills-LICENSE` and in `skills/emil-design-eng/LICENSE` and `skills/pick-ui-library/LICENSE`.
- Approved upstream commit: `cdc447ac47ade70daa931b5134a56f9ba0b26e95` (2026-11-29, "Package skills as a Claude Code plugin (#56)")
- Upstream folders: `skills/emil-design-eng`, `skills/pick-ui-library`

| Skill | Tree hash (`skillFolderHash`) | Extra files |
|---|---|---|
| emil-design-eng | `ebf92449d7cba03a5c49e6cd0a669402bfb9bb1a` | `LICENSE` (added) |
| pick-ui-library | `6821153d77a6ebf3111eef9c8dcff81fcea566be` | `LICENSE` (added); frontmatter adapted |

## nateherkai/scroll-craft

- Upstream: https://github.com/nateherkai/scroll-craft
- Licence: MIT, Copyright (c) 2026 Nate Herk. The full text is in `third-party/scroll-craft-LICENSE` and in `skills/scroll-craft/LICENSE`.
- Approved upstream commit: `75d81f74e83692add18cd7a8a8e078b8a887a579` (2026-09-30, "Security and Windows fixes, engine teardown (0.3.1)")
- Upstream folder: `plugins/nateherk-design/skills/scroll-craft`
- Paid service path: the skill ships `scripts/kie.mjs`, a client for the paid kie.ai service. It exits before any network call when no `KIE_AI_API_KEY` is present. It looks for the key in the environment, then in the nearest `.env` in the working directory or up to seven parent directories, so a key in a home-directory `.env` would be found. With a key it contacts `api.kie.ai` and uploads local reference images to `kieai.redpandaai.co`; `scripts/doctor.mjs --probe` calls it when a key is found. ValKhana keeps that path disabled: no key is provisioned on any machine, and the `valkhana-design` routing skill forbids it.
- Distribution: Windows Desktop only, for Codex, OpenCode and Antigravity. Desktop Claude Code keeps the marketplace plugin `nateherk-design` 0.3.1, whose skill folder tree equals the vendored tree at the time of pinning. The plugin cache on Windows has CRLF line endings, so its raw files hash differently; with line endings normalized to LF the tree is identical.

| Skill | Tree hash (`skillFolderHash`) | Extra files |
|---|---|---|
| scroll-craft | `f5edda1dc40e38659c3ff30db6216656759b6f03` | `LICENSE` (added), `CHANGELOG.md`, `engine/` (CSS, JS), `references/` (Markdown, HTML), `scripts/` (Node `.mjs`, `encode.sh`), `templates/FINGERPRINTS.md` |

## ValKhana adaptations to vendored skills

Four vendored design skills differ from upstream in exactly the ways below. Everything else is byte-identical to upstream, and CI enforces it by rebuilding the upstream tree from HEAD and comparing it with the upstream tree recorded here.

- **`LICENSE` added** to `interface-design`, `emil-design-eng`, `pick-ui-library` and `scroll-craft`, byte-identical to the matching file in `third-party/`. Reason: the Skills CLI copies only `skills/<name>/`, and the MIT text requires the notice in all copies or substantial portions of the software.
- **`pick-ui-library`: frontmatter line `disable-model-invocation: true` removed.** Reason: compatibility. The flag hides the skill from the model in Claude Code, OpenCode and Antigravity, and no harness offers a supported setting to override it.

| Skill | Adaptation | Upstream tree |
|---|---|---|
| interface-design | LICENSE added | `60daa768b428f42a2346c757ed9049602f5cbaa0` |
| emil-design-eng | LICENSE added | `8086a08e5ebde316c4b9226764f1f2196e1869fa` |
| pick-ui-library | LICENSE added; `disable-model-invocation: true` removed (line 4) | `334d4ea8c0e85462389925d88ffd513b8de7ae62` |
| scroll-craft | LICENSE added | `1093fb06f2978f2e366a25945a27d0220e377735` |

Traceability: upstream repository, then pinned commit, then upstream tree (this table), then canonical tree (the row in the vendored tables above), then the installed copy. Installed files on Windows differ from the canonical tree only by CRLF line endings.

## ValKhana-authored

These skills are written in this repository. They are not vendored and have no upstream. The repository CI reads this list.

- `valkhana-workflow` — ValKhana coordination and policy layer; baseline 2026-11-28. Refers to the TStack skills above by name only and copies none of their procedures.
- `valkhana-design` — ValKhana design routing skill; chooses the design skill or tool, keeps one design record per project, keeps paid paths off. Refers to the vendored design skills by name only and copies none of their procedures.

## Not included here

These are deliberately not in this repository:

- **Plugin-managed:** Modern Web Guidance and the Playwright plugin. Modern Web Guidance is reference only outside Claude Code: the skill runs `npx modern-web-guidance@latest` at run time, which a pinned repository cannot vouch for.
- **Project-local:** the Remotion and HyperFrames agent skills, which are recorded per project in each project's `skills-lock.json`.
- **Libraries, not skills:** Three.js and React Three Fiber.

## Evaluated and not adopted

- **Everything Claude Code** (ECC, `affaan-m/ECC`): RETIRED, dropped entirely by owner decision on 2026-12-02. Never install it from or alongside this repository; no selective adoption.
- **UI/UX Pro Max** and **Impeccable**: not adopted.
- **Taste Skill**: not part of default discovery.
- **Aceternity UI**: project-local component reference only, never a global skill.
- **Animate** (`cth9191/animate` @ `7e5eb56feb2dd573f890e1b7b34748af43d58263`, MIT): deferred until a project needs storyboard-first illustrated canvas explainers that HyperFrames or Remotion cannot serve.
- **Awesome DESIGN.md** (`VoltAgent/awesome-design-md` @ `fcc70284932276d085f01ef9f83edde90b1258cb`, MIT): reference only.
- **Remaining `emilkowalski/skills`** (same commit as above):
  - Deferred, installed per project only when needed: `review-animations`, `gestures`, `animation-performance`, `animate`, `choreograph`, `apple-design`, `animation-vocabulary`, `mobile-native`, `break-ui`, `find-animation-opportunities`, `remove-animations`, `prototype`.
  - Project-local or reference only: `ask-sonner`.
  - Rejected: `improve-animations`, `learn-taste`, `animate-expo`, `write-swift`, `ask-emil`.

## Licence restrictions for project-local libraries and tools (checked 2026-12-02)

These libraries and tools are used inside a project, never installed globally.

- **MIT** (shadcn/ui, Coss UI, Base UI, Radix, Sonner, Vaul, cmdk, Number Flow, Beautiful UI, three.js, React Three Fiber): keep the copyright and permission notice with copied source; keep a third-party notices file in shipped apps. No cost.
- **Apache-2.0** (React Aria, HyperFrames): ship a copy of the licence with distributed source or builds, retain notices, mark changed files. No upstream NOTICE files.
- **lucide-react:** ISC (Feather icons MIT); keep the notice in distributed copies. Use it instead of any paid icon set.
- **Beautiful UI:** MIT, but `sidebar-nav` needs paid Central Icons (Iconists licence, checked at install). Never install `sidebar-nav`, never set `CENTRAL_LICENSE_KEY`, and never run `npm install` in its repository; add single components through the registry.
- **React Bits:** MIT with Commons Clause. Use inside an application, site or product only. Never sell, sublicense or redistribute the components, tools, sounds or exports as a bundle, pack, ported library or hosted service. There is no public template repository containing them.
- **Remotion:** free only for an individual, a team of up to 3 people in total (contractors count), a qualifying non-profit, or evaluation; 4 or more people need a paid Company License. Never `@remotion/lambda` or `@remotion/cloudrun`; avoid client-side rendering (its telemetry cannot be disabled). Otherwise use HyperFrames.
- **HyperFrames:** Apache-2.0, free. Keep off cloud render, `auth login`, `share`, `media-use`/HeyGen, and ElevenLabs/Gemini keys. Telemetry off (`HYPERFRAMES_NO_TELEMETRY=1`, `DO_NOT_TRACK=1`).
- **FFmpeg:** the Desktop build is GPLv3 (`--enable-gpl --enable-version3`). Local use only; never ship the binary or link it into a product without GPL compliance.
- **scroll-craft:** MIT, but never run `kie.mjs`, never create a kie.ai key or `.env`; no paid API.
- **Vendored skills:** the MIT and Apache notices travel with each skill folder (see "ValKhana adaptations to vendored skills").

The licensing of ValKhana-authored text (`valkhana-workflow`, `valkhana-design`) is not decided here.
