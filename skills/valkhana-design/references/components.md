# Component libraries

Awareness list so agents reuse maintained libraries instead of hand-building. Project-local only; apply the rules below. Read the project's manifest for its framework before naming any of them. Return to [SKILL.md](../SKILL.md) for routing.

| Need | Library | Foundation or scope | Licence | Note |
|---|---|---|---|---|
| General application components | [shadcn/ui](https://ui.shadcn.com) | React and Tailwind CSS; CLI and registry | MIT | Check the registry for state components (empty, alert, skeleton) before hand-building them. |
| Professional product and business components | [Coss UI](https://coss.com/ui) | Base UI and Tailwind CSS v4; shadcn registry | MIT | Cal.com's design system, formerly Origin UI. |
| Behaviour primitives | [Base UI](https://base-ui.com), [Radix](https://www.radix-ui.com/primitives), [React Aria](https://react-aria.adobe.com) | Unstyled React primitives | MIT; MIT; Apache-2.0 | Only as the chosen system requires. |
| Toasts | [Sonner](https://sonner.emilkowal.ski) | React | MIT | Maintained. |
| Drawers | [Vaul](https://github.com/emilkowalski/vaul) | React | MIT | README says unmaintained; in new work prefer the chosen system's drawer. |
| Command menu | [cmdk](https://cmdk.paco.me) | React | MIT | No upstream commits since 2025-10; for new work prefer the chosen system's command or combobox. |
| Animated numbers | [Number Flow](https://number-flow.barvian.me) | React, Vue, Svelte and a web component | MIT | The only entry here that also works outside React. |
| AI interfaces, streaming, approvals | [Beautiful UI](https://beautifului.dev) (`slev12397/beautiful-ui`) | React and Tailwind CSS | MIT | Never install `sidebar-nav` or run `npm install` in its repository (paid Central Icons checks a key at install); add single components via its registry; use `lucide-react` (ISC) for icons. |
| Animated and interactive showpieces | [React Bits](https://reactbits.dev) | React | MIT with Commons Clause | Fine inside an application; never redistribute or resell the components as a library. No public template repository containing them. Check each component's heavy dependencies. |

## Rules

- All of these are PROJECT-LOCAL: install into a project only when that project needs it, never globally.
- Select one coherent primary system per project and keep an existing suitable one.
- Prefer official registries and documented CLIs. Follow each library's docs link above; this file carries no install commands or version numbers. In a non-interactive run, pass a flag for every prompt the CLI would ask, or it blocks.
- Every library here except Number Flow is React-only. For non-React projects use the framework's own component system.
- Apply the project's design record so components do not ship with generic default styling.
