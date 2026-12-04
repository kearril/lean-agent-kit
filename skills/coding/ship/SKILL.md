---
name: ship
description: End-to-end delivery pipeline once a plan is agreed — boundary check, vertical-slice implementation with tests, diff cleanup, and independent review to green.
argument-hint: 'Optional: target scope, spec path, or extra constraints'
disable-model-invocation: true
---

# Ship

Execute an agreed plan end-to-end without stopping for routine check-ins until the work is implemented, cleaned up, independently reviewed, and verified green.

Pause and ask the user **only** if you hit a genuine requirements ambiguity, an irreversible/destructive action, or an unexpected scope expansion.

## Phase 1: Confirm scope, reuse & seams

1. Read the files, callers, configs, and tests touched by the plan.
2. Apply the reuse ladder before creating anything new: skip unrequested flexibility, reuse existing repo helpers/patterns, prefer stdlib/installed deps, and keep new modules deep behind clean public seams.
3. State your concise plan (affected files, public seam, and verification command) in a few lines and proceed immediately—do not pause when the plan is already agreed.

## Phase 2: Vertical-slice implementation & verification

1. Implement in small, cohesive **vertical slices** rather than bulk code dumps.
2. Add or update behavior-focused tests at public seams (mock/fake only at external/network/time boundaries; never mock in-process collaborators).
3. Run the relevant tests, type-check, and linter after slices. If you hit an unclear failure or a first fix fails, switch to disciplined root-cause diagnosis (reproduce -> isolate -> fix -> regression test) instead of blind retries.

## Phase 3: Diff cleanup

Inspect only the current diff (`git diff HEAD` plus untracked files) and strip unnecessary bloat:

- Delete dead code, single-use pass-through wrappers, redundant defensive checks inside trusted boundaries, lazy type escapes, and narrating comments.
- **Never cut** trust-boundary validation, data-loss error handling, security, accessibility, domain invariants, or anything explicitly requested.
- Re-run verification to prove zero regression.

## Phase 4: Independent review & closure

1. Dispatch **one read-only subagent with a fresh context window** to review the full diff (and any untracked files in full) against:
   - Repo conventions (`AGENTS.md` / style docs if present),
   - Production risks & broken callers **outside the diff** (require a concrete failure case for every finding),
   - Alignment with the agreed plan/spec (missing requirements, scope creep, misimplementation).
2. Fix every valid bug, broken caller, security/data-loss risk, or spec gap found; skip pure style taste.
3. Re-run the full relevant verification suite after fixes (if fixes are substantial, run one quick follow-up check).
4. Report concisely: what changed, exact verification commands/results, any review findings fixed or intentionally deferred, and any remaining caveats.
