---
name: valkhana-design
description: Choose how to approach UI, frontend, design-system, component-library, animation, motion-graphics, video or 3D visual work in a ValKhana project. Use before starting such work. It routes to the right design skill or tool (frontend-design, interface-design, scroll-craft, emil-design-eng, pick-ui-library, modern-web-guidance) and to the motion and component references. It arbitrates between those skills and does not replace any of them.
---

# ValKhana design

Router only. It picks the skill or tool, keeps one design record per project, keeps paid paths off, and says which machine does the work. Procedure, taste and checklists stay in the routed skills. Review and merge policy stays in `valkhana-workflow`.

## Before designing

1. Settle the audience, the outcome and the primary actions.
2. Inspect the project's visual identity, design record and component system.
3. Reuse the tokens in the project's design record; define them only if none exist. A component system's generated default tokens are not project tokens: override them.
4. Choose maintained components before hand-building any.
5. Keep hierarchy clear and accents restrained; allow at most one standout treatment.
6. Storyboard or set keyframes before any expensive render.
7. Verify the rendered result (see Verify). Record only consequential decisions.

## Routing

| Task | Skill or tool | Intended distribution |
|---|---|---|
| Marketing, landing or editorial page | `frontend-design` | Desktop, Main; later Hub, Auxiliary |
| Product UI, dashboards, admin, business apps | `interface-design` | Desktop, Main; later Hub, Auxiliary |
| Scroll-driven premium site | `scroll-craft` | Windows Desktop only |
| Interaction polish, transitions, microinteractions | `emil-design-eng` | Desktop, Main; later Hub |
| Genuine library gap the project's own component system does not cover | `pick-ui-library` | Desktop, Main; later Hub |
| Web platform implementation guidance | `modern-web-guidance`, where installed | Desktop Claude Code plugin; elsewhere reference only |
| Motion, video, 3D | [references/motion.md](references/motion.md) | Rendering on Windows Desktop only |
| Component choices | [references/components.md](references/components.md) | Any |

- Distribution above is intended. Installation is per machine (Windows Desktop and Main today; Hub and Auxiliary are outside the current deployment scope); the repository cannot confirm what is installed where, so check before relying on a skill.
- Use ONE primary design skill per task. If two apply, the more specific task row wins. `emil-design-eng` may be added as a secondary skill for interaction polish only.
- These routed skills take precedence over any other design skills or plugins installed on a machine.

## Rules

Each rule names what it overrides.

- **One design record per project.** If the project has `DESIGN.md` (or an existing native design-system or token convention), that is the record: read and save decisions there, and do not create `.interface-design/system.md`. This overrides `interface-design`, which reads that file (`SKILL.md` lines 267, 288) and offers to write it (303, 311, 320); skip its "always offer to save" step and save to the record instead. If the project has only `.interface-design/system.md`, keep using it and add no `DESIGN.md`. Never maintain both: if both exist, use `DESIGN.md`, say that they conflict, propose merging `system.md` into it, and never update `system.md`.
- **Existing stack and component system win.**
  - Read the project's manifest (for example `package.json`) for its framework before naming any library, and never name one whose framework does not match.
  - Never add React to a non-React project (server-rendered Frappe/Jinja, Vue, Svelte, plain HTML).
  - Never add a second primitive, toast, drawer or command library; one primary component system per project.
  - `pick-ui-library` is for a genuine gap after that check. This router's rules win over its picks: its list omits shadcn/ui, Radix, React Aria and Coss UI and assumes React, so keep the project's existing component system and never apply it to a non-React project.
- **Zero additional cost.** This overrides the `scroll-craft` steps that use kie.ai (`SKILL.md` at commit `75d81f74`, the same text as plugin `nateherk-design` 0.3.1: lines 8-9, 198-202, 318-319).
  - Never run `scripts/kie.mjs` (any subcommand) or `scripts/doctor.mjs --probe`. Plain `doctor.mjs` is fine; its "key not set" warning is expected and stays unfixed.
  - Never create a `.env` holding a kie.ai key, in the project or any parent folder; both scripts search parent folders for one.
  - Use owner-supplied or locally produced assets only.
  - No ElevenLabs, HeyGen, Remotion Lambda/Cloud Run, or any other paid API or subscription.
  - Set `DISABLE_TELEMETRY=1 DO_NOT_TRACK=1`.
  - If a capability cannot be done free, stop and say so.
- **Design references.** Awesome DESIGN.md is reference only. Fetch ONE file by pinned raw URL to a scratch path, never over the project's own record: `https://raw.githubusercontent.com/VoltAgent/awesome-design-md/fcc70284932276d085f01ef9f83edde90b1258cb/design-md/<slug>/DESIGN.md`. Never copy a brand's name, logo, typeface or trade dress.
- **Missing skill.** If a routed skill is not installed on this machine or harness, say so and name where it is available. Do not improvise its procedure. The same applies when a routed skill points to a sibling skill that is not installed (for example `emil-design-eng` to `choreograph`): skip that part.
- **Routed skill quirks.** A routed skill's canned opening reply applies only when it is invoked with no task; with a task in hand, skip it. Never run `scroll-craft` through a directory junction or symlink: `scripts/workspace.mjs` silently does nothing that way, so use the real path or a copied install.

## Verify

- Use the project's Playwright setup, or the available Playwright tooling, to check responsive layouts, keyboard navigation and focus, accessibility, reduced motion, loading, empty and error states, and functional interactions. Install browser tooling in the project or build folder only (for example `playwright-core` for `scroll-craft`'s `shoot.mjs`), never globally.
- Passing tests do not establish visual quality. Open and look at representative screenshots.
- Get a bounded independent design and technical review per `valkhana-workflow`.

## Reference index

| File | Read when… |
|---|---|
| [references/motion.md](references/motion.md) | The work involves animation, motion graphics, video, 3D or scroll effects, or you must pick a motion tool. |
| [references/components.md](references/components.md) | You are choosing or adding UI components, primitives, toasts, drawers, command menus or animated numbers. |
| [OWNERSHIP.md](OWNERSHIP.md) | You need the ownership and usage terms of this skill. |
