---
name: why
description: Use for "why does X work this way", "why we picked Y", design rationale, regressions, postmortems, or data-backed thresholds. Returns a cited read on decisions and tradeoffs. Use how for runtime behavior.
disable-model-invocation: true
---

# Why

Answer from the record, not the code: read the commits (`git log`, `git blame`), PR or issue discussions (via `gh` or repo tools if available), and ADRs or docs that introduced the target and each later change, and check other available sources if the trail is thin.

Cite what the authors actually wrote, mark your own inferences explicitly as inferences, and state plainly what the record does not answer.
