---
name: how
description: 'Use for "how does X work", code walkthroughs before changing something, and placement, ownership, or layering questions ("where should this live", "which package owns this", "is this the right layer"). Explains subsystem architecture, runtime flow, and onboarding mental models. Use why for motivation.'
disable-model-invocation: true
---

# How

Explore the codebase to answer "how does X work?" and placement/ownership/layering questions.

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explain

Spawn one read-only subagent with a fresh context window that explores and explains in one pass. Give it the user's question and this brief:

> You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. They should understand the architecture well enough to start working in it confidently. Cite concrete file paths and symbols rather than hand-waving.
>
> If the question asks about placement, ownership, or layering ("where should this live?", "which module owns this?", "is this the right layer?"), also compare against existing module boundaries and precedent in the repo, give a clear recommended location with concrete rationale, and call out which layers it should **not** live in.
>
> You have read-only access to the codebase.

## 2. Present

Present the subagent's output. Light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.
