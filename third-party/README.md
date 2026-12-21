# Third-party licence texts

Verbatim copies of the root `LICENSE` of each upstream, taken from the pinned commit. The `pstack-LICENSE` copy has LF line endings where upstream has CRLF; the text is otherwise identical. Details are in [`SOURCES.md`](../SOURCES.md).

| File | Skill folders | Upstream | Commit |
|---|---|---|---|
| `interface-design-LICENSE` | `skills/interface-design` | https://github.com/Dammyjay93/interface-design | `2f9be3206855bcb2d1d0af262c8bae25cba6658d` |
| `emilkowalski-skills-LICENSE` | `skills/emil-design-eng`, `skills/pick-ui-library` | https://github.com/emilkowalski/skills | `cdc447ac47ade70daa931b5134a56f9ba0b26e95` |
| `scroll-craft-LICENSE` | `skills/scroll-craft` | https://github.com/nateherkai/scroll-craft | `75d81f74e83692add18cd7a8a8e078b8a887a579` |
| `pstack-LICENSE` | `skills/correct`, `skills/create-verification-skill`, `skills/why`, `skills/in-your-own-words`, `skills/benchmark-checklist` (copied into each folder). Also credits three ideas rewritten in `skills/catch-up` (see `SOURCES.md`, "PStack") | https://github.com/cursor/plugins (`pstack/`, and `harness/pstack` for the catch-up ideas) | `6e5454d3122958dd6a90e7299668a37cf2440ec3` (skills); `37a77f767cd0a409a746e00bff005f6a9166d218` (catch-up ideas) |

`skills/frontend-design` (anthropics/skills, Apache-2.0) carries its own `LICENSE.txt` inside the folder. The TStack licence is the repository `LICENSE`, and each TStack skill folder carries a byte-identical copy as `skills/<name>/LICENSE`.

`skills add` copies only the selected skill folder, so each of the four MIT design skills carries a byte-identical copy of its licence as `skills/<name>/LICENSE`, and CI checks that it equals the file here. The MIT text requires the notice in all copies or substantial portions of the software, not only on redistribution. The TStack folders carry their notice the same way (root `LICENSE` copy), and CI checks it.
