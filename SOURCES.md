# Approved skill sources

Each vendored entry is a reviewed upstream skill folder, pinned to an approved upstream commit. It is byte-identical to upstream except for the documented adaptations (see "ValKhana adaptations to vendored skills"): an added `LICENSE` notice file in the nine TStack skills and four design skills, and one frontmatter line in `pick-ui-library`. The **tree hash** is the Git tree SHA of the folder, which the Skills CLI records as `skillFolderHash` in the global lock file (`~/.agents/.skill-lock.json`). If the two match, the installed copy came from the approved tree. A project `skills-lock.json` written by `skills@1.9.0` stores a SHA-256 `computedHash` instead, which is not a Git tree hash; there, compare the installed files with the repository at the pinned commit.

## t3dotgg/tstack

- Upstream: https://github.com/t3dotgg/tstack
- Licence: MIT, Copyright (c) 2026 Theo Browne. The full text is in the root `LICENSE`, which applies to the vendored TStack content only, not to ValKhana-authored skills. Each TStack skill folder also carries a byte-identical copy as `skills/<name>/LICENSE`, so the notice accompanies every installed copy; `skills/valkhana-workflow/references/third-party-notices.md` repeats it for readers of the workflow skill. The upstream skill content (`SKILL.md`, scripts and other files) is unmodified; the `LICENSE` file is the only addition and is an accompanying distribution notice, not upstream content.
- Approved upstream commit: `b4260d887cf22bd26617cdf86847138577d46414` (2026-12-13, "Simplify loop, PR, and review skills"). Previously approved: `11e37a74d0a6868c121cd0910ab2b3bd9873b92a` (2026-11-11). The `catch-up` skill is taken from the same commit as a ValKhana adaptation (see below).
- Imported into this repository at commit `6e8f3c71bd228fabab681c6daf923efa01532611` (2026-11-17). The `workflow-v2` change (2026-12-19) re-copied the nine TStack folders from the pinned commit above; every file blob except the added `LICENSE` equals upstream. The tree hashes below are the canonical trees, that is upstream plus the added `LICENSE`; the upstream trees are recorded under "ValKhana adaptations to vendored skills".

| Skill | Tree hash (`skillFolderHash`) | Extra files |
|---|---|---|
| babysit-pr | `80344745f67e7814a0e8d502d811ab8950195123` | `scripts/pr-wait`, `LICENSE` (added) |
| council | `78395876308172abc65e7e3dc8f4e57e65ddc278` | `LICENSE` (added) |
| file-pr | `d2e7109bce91f77d9601edc082f06d6c235fc98c` | `LICENSE` (added) |
| full-send | `08428337bf01ba76fd131b18766c4cd2d558c715` | `agents/openai.yaml`, `LICENSE` (added) |
| full-stop | `96b9b67181f2e79df82c5e3e9552ef179f6dd0ef` | `agents/openai.yaml`, `LICENSE` (added) |
| leaving-pr-comments | `7fbf6ec806f704c82e6ba8b5bb990b0c0d772d76` | `agents/openai.yaml`, `LICENSE` (added) |
| modernize | `482764efaf08257dcd9d7cc48145d63345811e87` | `agents/openai.yaml`, `LICENSE` (added) |
| sol-loop | `8e6e15ff8d51deb7b96ddd3d8875c1f8648206ec` | `LICENSE` (added) |
| takeover | `efa320fe6a24af86ebf0e609be94858744ee415b` | `LICENSE` (added) |

## PStack (ideas credited; six skills adapted)

- Upstream: `harness/pstack` in https://github.com/cursor/plugins at commit `37a77f767cd0a409a746e00bff005f6a9166d218` (the `cursor/plugins` tree at `37a77f76`).
- Licence: MIT, Copyright (c) 2026 Lauren Tan. The full text is in `third-party/pstack-LICENSE`.
- Used: three small ideas, rewritten in our own words inside `catch-up` (not copied): the short reply format (ketchup), "verify inherited claims before acting" (session pickup), and the checks before removing a worktree (worktree cleanup). No other PStack file is copied.
- Adapted (not vendored): the five skills `correct`, `create-verification-skill`, `why`, `in-your-own-words` and `benchmark-checklist` are adapted from `pstack/skills/` in https://github.com/cursor/plugins at commit `6e5454d3122958dd6a90e7299668a37cf2440ec3`. The sixth, `blast-radius`, is adapted from `pstack/skills/blast-radius` in the same repository at commit `0e62c9820c8b4a4b755e5fd3d7942635298fdd4d`. They are listed in the adaptations table below. Their `LICENSE` is byte-identical to `third-party/pstack-LICENSE`.
- Principles: `make-operations-idempotent` and `encode-lessons-in-structure` from the same commit are summarised, not copied, in `valkhana-workflow`.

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
- Distribution: Windows Desktop only, for Codex, OpenCode and Antigravity. Desktop Claude Code keeps the marketplace plugin `nateherk-design` 0.3.1, whose skill folder tree equals the UPSTREAM tree `1093fb06f2978f2e366a25945a27d0220e377735`. The locally vendored (canonical) tree below is that upstream tree plus `LICENSE`. The plugin cache on Windows has CRLF line endings, so its raw files hash differently; with line endings normalized to LF the tree is identical. That plugin is packaged and distributed by the upstream author through the Claude Code marketplace, not by this repository; its plugin directory does not contain the upstream root `LICENSE` (its `marketplace.json` declares `"license": "MIT"`). Claude Code manages and replaces the plugin cache on updates, so do not edit the cache to add a notice; the licence text is kept here in `third-party/scroll-craft-LICENSE` and in `skills/scroll-craft/LICENSE`.

| Skill | Tree hash (`skillFolderHash`) | Extra files |
|---|---|---|
| scroll-craft | `f5edda1dc40e38659c3ff30db6216656759b6f03` | `LICENSE` (added), `CHANGELOG.md`, `engine/` (CSS, JS), `references/` (Markdown, HTML), `scripts/` (Node `.mjs`, `encode.sh`), `templates/FINGERPRINTS.md` |

## ValKhana adaptations to vendored skills

Thirteen vendored skills (four design skills and the nine TStack skills) differ from upstream in exactly the ways below. Everything else is byte-identical to upstream, and CI enforces it by rebuilding the upstream tree from HEAD and comparing it with the upstream tree recorded here.

- **`LICENSE` added** to `interface-design`, `emil-design-eng`, `pick-ui-library` and `scroll-craft`, byte-identical to the matching file in `third-party/`, and to all nine TStack skills (`babysit-pr`, `council`, `file-pr`, `full-send`, `full-stop`, `leaving-pr-comments`, `modernize`, `sol-loop`, `takeover`), byte-identical to the root `LICENSE`. Reason: the Skills CLI copies only `skills/<name>/`, and the MIT text requires the notice in all copies or substantial portions of the software.
- **Six PStack skills (adapted, not vendored):** `correct`, `create-verification-skill`, `why`, `in-your-own-words`, `benchmark-checklist` and `blast-radius` are ValKhana adaptations of the upstream skills at the pinned PStack commits (see "PStack"; `blast-radius` is from `0e62c9820c8b4a4b755e5fd3d7942635298fdd4d`, the others from `6e5454d3122958dd6a90e7299668a37cf2440ec3`). Each keeps the MIT notice as `LICENSE`, byte-identical to `third-party/pstack-LICENSE`, and each header lists its changes. Upstream trees are recorded for traceability; CI checks the `LICENSE` twin only.
- **`catch-up` (adapted, not vendored):** rewritten for ValKhana (Claude-only, owner-thread list rule, PStack ideas folded in) from the TStack `catch-up` at the pinned commit. It keeps the TStack MIT notice as `LICENSE` (byte-identical to the root `LICENSE`) and is listed here, not in the vendored tables. CI accepts it by this table and checks only its `LICENSE` twin.
- **TStack: only the notice is added.** The upstream skill content (`SKILL.md` instructions, scripts and other files) and the approved upstream commit `b4260d887cf22bd26617cdf86847138577d46414` are unchanged. The added `LICENSE` is an accompanying distribution notice, not upstream skill content.
- **`pick-ui-library`: frontmatter line `disable-model-invocation: true` removed.** Reason: compatibility. The flag hides the skill from the model in Claude Code, OpenCode and Antigravity, and no harness offers a supported setting to override it.

| Skill | Adaptation | Upstream tree |
|---|---|---|
| interface-design | LICENSE added | `60daa768b428f42a2346c757ed9049602f5cbaa0` |
| emil-design-eng | LICENSE added | `8086a08e5ebde316c4b9226764f1f2196e1869fa` |
| pick-ui-library | LICENSE added; `disable-model-invocation: true` removed (line 4) | `334d4ea8c0e85462389925d88ffd513b8de7ae62` |
| scroll-craft | LICENSE added | `1093fb06f2978f2e366a25945a27d0220e377735` |
| babysit-pr | LICENSE added (MIT notice must accompany copies) | `0ca84e22a287f5e7e80800f45f1fbb1ae8621688` |
| council | LICENSE added (MIT notice must accompany copies) | `a1755cc3dd5552089d6f57e63bca1a884b0f4da1` |
| file-pr | LICENSE added (MIT notice must accompany copies) | `41776bef25932b4327776d5da94c0989f31dc63f` |
| full-send | LICENSE added (MIT notice must accompany copies) | `587876e9f070885b28ca1d89239068a82d978ed8` |
| full-stop | LICENSE added (MIT notice must accompany copies) | `d6c9563e122ce8f0f5dc0f2582480236f8019100` |
| leaving-pr-comments | LICENSE added (MIT notice must accompany copies) | `676a9387a6b4a9e0d3ac2ed0eca3e86fe97598c0` |
| modernize | LICENSE added (MIT notice must accompany copies) | `270a6d4356e0150a81d595023b9f5a5951ced560` |
| sol-loop | LICENSE added (MIT notice must accompany copies) | `1e5b5a3b5469af92676b2aa711933664848ce470` |
| takeover | LICENSE added (MIT notice must accompany copies) | `54cfa8d25b9a356cc826daa964979e8cdce377ad` |
| catch-up | ValKhana adaptation of upstream `catch-up` at the pinned commit (rewritten for ValKhana; `LICENSE` added). Upstream tree recorded for traceability; CI checks the `LICENSE` twin only. Credits PStack ideas (see "PStack"). | `eb913f41edd594e313908dfe787d76a0bc10082f` |
| correct | ValKhana adaptation of PStack `correct` at cursor/plugins `6e5454d3122958dd6a90e7299668a37cf2440ec3` (`LICENSE` added; changes in the header). CI checks the `LICENSE` twin only. | `5ebee6f7fe9cd7f97b1c698dbbf4f19ed8c4c5f4` |
| create-verification-skill | ValKhana adaptation of PStack `create-verification-skill` at `6e5454d3122958dd6a90e7299668a37cf2440ec3` (`LICENSE` added; `references/` kept; changes in the header). CI checks the `LICENSE` twin only. | `5aa2dae2726d09d219397fbbedc1e9500a239d28` |
| why | ValKhana adaptation of PStack `why` at `6e5454d3122958dd6a90e7299668a37cf2440ec3` (`LICENSE` added; changes in the header). CI checks the `LICENSE` twin only. | `2608dc2d93794dd7060b826b81b6da0be6bc673c` |
| in-your-own-words | ValKhana adaptation of PStack `in-your-own-words` at `6e5454d3122958dd6a90e7299668a37cf2440ec3` (`LICENSE` added; changes in the header). CI checks the `LICENSE` twin only. | `e5ff93020dd4ed33b80d9df9a235d1945c676a0d` |
| benchmark-checklist | ValKhana adaptation of PStack `benchmark-checklist` at `6e5454d3122958dd6a90e7299668a37cf2440ec3` (`LICENSE` added; playbook links dropped; changes in the header). CI checks the `LICENSE` twin only. | `95621ebe5e1571f3689186adc741c2de2ab96552` |
| blast-radius | ValKhana adaptation of PStack `blast-radius` at cursor/plugins `0e62c9820c8b4a4b755e5fd3d7942635298fdd4d` (`LICENSE` added; arena step and unslop pointer dropped; "When to use" added; changes in the header). CI checks the `LICENSE` twin only. | `88d9b57545971959dd93878d6c6ac7f3a84737b8` |

Traceability: upstream repository, then pinned commit, then upstream tree (this table), then canonical tree (the row in the vendored tables above), then the installed copy. On Windows an unmodified installed copy differs from the canonical tree only by CRLF line endings; the lock entry identifies the source revision, so compare the installed files themselves to confirm their contents.

## ValKhana-authored

These skills are written in this repository. They are not vendored and have no upstream. The repository CI reads this list. They are proprietary (the repository is publicly visible, but no licence is granted): © 2026 the ValKhana repository owner (GitHub: Hurbur), all rights reserved, for use on the owner's own machines and projects only. No open-source licence is granted, and the root `LICENSE` (MIT, Theo Browne) applies to the vendored TStack content only, not to these skills. Each carries an `OWNERSHIP.md` notice that travels with installed copies. They reference third-party skills by name only; those stay under their own licences.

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
