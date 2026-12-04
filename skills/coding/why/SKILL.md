---
name: why
description: 'Use for "why does X work this way", "why we picked Y", design rationale, regressions, postmortems, or data-backed thresholds. Returns a cited read on decisions and tradeoffs. Use how for runtime behavior.'
disable-model-invocation: true
---

# Why

Answer from the record, not the code: investigate historical intent and tradeoffs rather than guessing rationale from current implementation.

## 1. Investigate

Spawn one read-only subagent with a fresh context window so git and PR output does not clutter the main session. Give it the user's question and this brief:

> Investigate why the target exists or behaves the way it does using primary records, not guesswork from code shape:
>
> - Read git history (`git log`, `git blame`), using `git log --follow`, `-S`, or `-L` when code was moved or renamed.
> - Check PR/issue discussions (via `gh` or repo tools if available), ADRs, changelogs, and design docs that introduced or later modified the target.
> - Distinguish the original introducing rationale from later modifications along a clear timeline.
> - Cite exact commits, PRs, docs, and what the authors actually wrote.
> - Mark any inference explicitly as an inference.
> - If history is thin (e.g. shallow clone, squash merge, missing PRs, or undocumented decision), state the gap plainly instead of fabricating a reason.
>
> You have read-only access to the codebase.

## 2. Present

Present the subagent's cited findings with its confidence distinctions intact. Light edits for clarity are fine; do not smooth away explicit gaps or hedges.
