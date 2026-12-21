---
name: why
description: "Use for 'why does X work this way', 'why we picked Y', design rationale, regressions, postmortems, or data-backed thresholds, and before changing existing behaviour. Returns a cited read on decisions and tradeoffs. For runtime behaviour, read the code and tests instead."
disable-model-invocation: true
---

# Why

Adapted from cursor/plugins pstack (MIT) at 6e5454d3122958dd6a90e7299668a37cf2440ec3; changes: the pointer to a runtime-behaviour skill is replaced by a plain rule (that skill is not installed), the record is read with `git` and `gh` commands named here, and the answer is used before changing existing behaviour. ValKhana adaptation (see `LICENSE` and `SOURCES.md`).

Answer from the record, not the code: read the commits and PR discussions that introduced the target and each later change, and other sources if the trail is thin. Useful commands: `git log -S "<text>"`, `git log -- <path>`, `git blame <path>`, `gh pr list --search "<text>" --state all`, and `gh pr view <number> --comments`.

Cite what the authors wrote, mark your own inferences as inferences, and say what the record does not answer.

Use it before changing existing behaviour. If the record gives a reason for the current behaviour, the change must address that reason or say why it no longer applies.
