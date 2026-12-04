---
name: debug
description: 'Systematic diagnosis loop for hard bugs, elusive or flaky failures, performance regressions, and issues whose root cause is unclear. Use when the user asks to diagnose a bug, a first fix failed, or the root cause is not obvious.'
---

# Debug

A disciplined diagnosis loop for non-obvious, flaky, or previously misdiagnosed bugs.

**Fast path:** if a stack trace, failing test, or a brief targeted read of the relevant code pinpoints an unmistakable, localized root cause, skip Phases 2–3: confirm the red signal, add/run the regression test, apply the minimal fix, and complete Phase 5 cleanup.

## Redact

Always redact secrets (`<REDACTED>`) before showing commands, logs, or captured artifacts. Keep credentials in environment variables, and quote only signal-bearing lines from traces or headers. If redacted output is insufficient to diagnose, tell the user what is missing.

## Phase 1: Build, confirm & shrink a tight failing loop

Before modifying production code or declaring a root cause, establish **one fast, agent-runnable command** that reproduces the **user's exact symptom** and goes red on this bug / green once fixed. Reading relevant code first to locate the right seam is fine—jumping straight to edits or unverified theories is not.

- **Tighten the loop**: narrow test scope, skip unrelated init, assert the exact symptom (not merely "did not crash"), and pin non-determinism (time, RNG seed, isolated filesystem/network).
- **Non-deterministic bugs**: raise the reproduction rate first (repeat 100x, parallelize, add stress, narrow timing windows) until it fails reliably enough to test hypotheses against.
- **Shrink only as far as helpful**: trim obviously irrelevant inputs, config, or setup so the signal is clean and fast; do not burn rounds proving strict 1-minimality once the repro is already small and clear.
- **If you genuinely cannot build a loop**: stop, report what you tried, and ask the user for environment access, a redacted artifact (log/HAR/dump), a structured manual repro checklist, or permission to add temporary instrumentation.

Done when you have run the command at least once, confirmed it matches the user's exact failure mode, and captured the redacted failing output.

## Phase 2: Hypothesise

List the plausible **falsifiable hypotheses**, ranked by likelihood (one is enough when a single clear mechanism already explains the evidence). Each hypothesis must state a concrete test prediction:

> "If `<X>` is the cause, then `<probe Y>` will show `<observable Z>`."

Start testing from #1 immediately—pause for user input only if a probe is destructive, costly, or requires access you lack.

## Phase 3: Probe & isolate

Map every probe to a specific prediction from Phase 2.

- **Prefer automated, non-interactive probes**: targeted assertions, throwaway repro scripts, or surgical logs at boundaries that separate hypotheses (interactive debuggers are rarely practical in CLI harnesses). Never dump everything and search through it later.
- **Tag every temporary debug log** with one unique prefix (e.g. `[DEBUG-a4f2]`) so cleanup is a single search across the repo.
- **Attack the premise**: if two consecutive hypotheses or fix attempts along the same line fail, stop patching and question shared assumptions (wrong file/build/process, stale cache, misread contract, or an upstream/downstream system).
- **Performance regressions**: measure first (timing harness, profiler, query plan), then bisect—do not guess from logs.

## Phase 4: Fix + regression test

Write the regression test **before the fix** whenever a **correct seam** exists (one that exercises the real trigger chain as callers hit it). If no suitable seam exists, flag the architectural gap explicitly instead of writing a misleading shallow test.

1. Turn the repro into a failing regression test at the right seam and verify it fails with the **same symptom** on unfixed code.
2. Apply the minimal fix and verify the regression test passes.
3. Re-run the Phase 1 command against the original un-shrunk scenario.

If the root cause is a misuse pattern likely to recur (an API that is easy to call wrong, a construct that keeps causing this class of bug), propose a lint rule, type constraint, or API change that makes it impossible, not just this one fix.

## Phase 5: Cleanup & report

Before declaring done:

- [ ] Original repro verified green (show real passing output)
- [ ] Regression test passes (or missing seam explicitly noted)
- [ ] All `[DEBUG-...]` logs removed (verified by searching the repo)
- [ ] Throwaway harnesses deleted
- [ ] Confirmed root cause stated clearly in the final report (and commit message if committing)
