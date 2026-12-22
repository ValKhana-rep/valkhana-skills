# Third-party notices

The TStack skills (file-pr, babysit-pr, full-stop, full-send, sol-loop, council, leaving-pr-comments, takeover, modernize) are distributed from this repository. Their content is an unmodified copy of t3dotgg/tstack at commit b4260d887cf22bd26617cdf86847138577d46414. The `catch-up` skill is a ValKhana adaptation of the TStack `catch-up` skill at the same commit; it keeps this notice. It also credits three ideas taken from PStack (MIT, Copyright (c) 2026 Lauren Tan), whose notice is in its own section below. The six PStack skills and two PStack principles are credited in the last section below. Each TStack skill folder also carries this same notice as its own `LICENSE` file, so it accompanies a copy of any one skill; this file remains the notice for readers of the workflow skill.
This notice covers those skills only, not ValKhana-authored skills (see `OWNERSHIP.md`). The licence text below is the repository root `LICENSE`, identical to the upstream `LICENSE`.

```text
MIT License

Copyright (c) 2026 Theo Browne

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## PStack (ideas credited)

Three small ideas in `catch-up` (the reply format, verifying inherited claims, and the checks before removing a worktree) were rewritten in our own words from PStack, `harness/pstack` in cursor/plugins at commit 37a77f767cd0a409a746e00bff005f6a9166d218. No PStack file is copied into `catch-up`. The MIT notice is in `third-party/pstack-LICENSE`, reproduced below.

```text
MIT License

Copyright (c) 2026 Lauren Tan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## PStack skills and principles (credited)

The skills `correct`, `create-verification-skill`, `why`, `in-your-own-words`, `benchmark-checklist` and `blast-radius` are ValKhana adaptations of `pstack/skills/` in https://github.com/cursor/plugins (at commit `6e5454d3122958dd6a90e7299668a37cf2440ec3`, and `blast-radius` at commit `0e62c9820c8b4a4b755e5fd3d7942635298fdd4d`; upstream tree hashes are recorded in `SOURCES.md`). Each skill's header lists what changed. Each of the six skill folders carries the MIT notice as its own `LICENSE` file, byte-identical to `third-party/pstack-LICENSE`, and the notice text is the PStack section above (MIT License, Copyright (c) 2026 Lauren Tan).

The principles `make-operations-idempotent` and `encode-lessons-in-structure` from the same upstream are summarised in `valkhana-workflow` in two or three rewritten lines each. No upstream principle file is copied.
