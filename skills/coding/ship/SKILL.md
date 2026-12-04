---
name: ship
description: End-to-end delivery orchestrator once a plan is agreed — runs architect, tdd, unslop, and an isolated code-review to green without routine check-ins.
argument-hint: 'Optional: target scope, spec path, or extra constraints'
disable-model-invocation: true
---

# Ship

Orchestrate an agreed plan through implementation, cleanup, and independent review without stopping for routine check-ins.

Pause and ask the user **only** for genuine requirements ambiguity, irreversible/destructive actions, or unexpected scope expansion.

## Loading rule

Load each stage's sibling skill **only when entering that stage**—never read all skills up front. Read the sibling `SKILL.md` directly (paths match both in this repo and after flattened installation). If a sibling skill is not installed in the current environment, carry out that stage's stated goal directly.

## Pipeline

### 1. Boundary check *(skip for small, localized edits)*

If the plan introduces a new module, public seam, or non-trivial structural change, read [architect](../architect/SKILL.md) and apply its reuse ladder and boundary checks. Because the plan is already agreed, state your chosen boundary briefly and **proceed without pausing** unless a real ambiguity surfaces.

### 2. Vertical-slice implementation & verification

Read [tdd](../tdd/SKILL.md) and implement the agreed scope in small, tested vertical slices through public seams, running the relevant tests, type-check, and linter as you go. If an unclear failure or failed fix arises, let `debug` take over rather than guessing.

### 3. Diff cleanup

Once tests pass, read the `## Code` section of [unslop](../unslop/SKILL.md) and strip bloat strictly within the current diff (`git diff HEAD` plus untracked files), then re-run verification to prove zero regression.

### 4. Independent review & closure

Do **not** load the review rules into this main session. Instead, dispatch a **read-only subagent with a fresh context window**, instructing it to read [code-review](../code-review/SKILL.md) and review the current working-tree changes (`git diff HEAD` plus any untracked files in full) against both Standards and the agreed plan/spec.

Fix every valid bug, broken caller, security/data-loss risk, or spec gap the reviewer reports (skip pure style taste), re-run the full relevant verification suite, and report concisely: what changed, exact verification commands/results, and any findings fixed or intentionally deferred.
