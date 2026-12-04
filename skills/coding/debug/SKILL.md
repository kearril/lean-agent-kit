---
name: debug
description: 'Systematic diagnosis loop for hard bugs, elusive or flaky failures, performance regressions, and issues whose root cause is unclear. Use when the user says "diagnose" or "debug this", a first fix failed, or the root cause is not obvious from the stack trace.'
---

# Debug

A discipline for hard bugs whose root cause is not immediately obvious.

**Fast path:** if an existing stack trace or failing test already pinpoints an unmistakable, localized root cause (e.g. a typo, null dereference, or single wrong argument), skip Phases 2-4 — confirm the red signal, write/run the regression test, apply the minimal fix, and finish Phase 6 cleanup. For anything non-obvious, flaky, or previously misdiagnosed, follow all phases strictly.

## Redact

This skill has you show commands, outputs, and captured artifacts. **Redact every secret first**: write `<REDACTED>` in its place. Build loops against env vars so credentials stay in the environment rather than in what you show. Captured artifacts carry auth headers: quote only the lines that carry the signal.

If the redacted output is not enough to diagnose the bug, say so and ask the user.

## Phase 1: Build a feedback loop

**This is the skill.** Everything else is mechanical. If you have a **tight** pass/fail signal for the bug (one that goes red on _this_ bug), you will find the cause; bisection, hypothesis-testing, and instrumentation all just consume it. If you do not have one, no amount of staring at code will save you.

Spend disproportionate effort here. **Be aggressive. Be creative. Refuse to give up.**

### Ways to construct one, in roughly this order

1. **Failing test** at whatever seam reaches the bug: unit, integration, e2e.
2. **Curl / HTTP script** against a running dev server.
3. **CLI invocation** with a fixture input, diffing stdout against a known-good snapshot.
4. **Headless browser script** (Playwright / Puppeteer) that drives the UI and asserts on DOM, console, or network.
5. **Replay a captured trace.** Save a real network request, payload, or event log to disk; replay it through the code path in isolation.
6. **Throwaway harness.** Spin up a minimal subset of the system (one service, mocked deps) that exercises the bug code path with a single function call.
7. **Property / fuzz loop.** If the bug is "sometimes wrong output", run 1000 random inputs and look for the failure mode.
8. **Bisection harness.** If the bug appeared between two known states (commit, dataset, version), automate "boot at state X, check, repeat" so you can `git bisect run` it.
9. **Differential loop.** Run the same input through old-version vs new-version (or two configs) and diff outputs.
10. **Structured human-in-the-loop checklist.** Last resort. If a human must trigger the UI or hardware, give them a numbered, repeatable step list and ask for exact captured logs/output.

Build the right feedback loop, and the bug is 90% fixed.

### Tighten the loop

Treat the loop as a product. Once you have _a_ loop, **tighten** it:

- Can it be faster? (Cache setup, skip unrelated init, narrow the test scope.)
- Can the signal be sharper? (Assert on the specific symptom, not "did not crash".)
- Can it be more deterministic? (Pin time, seed RNG, isolate filesystem, freeze network.)

A 30-second flaky loop is barely better than no loop; a 2-second deterministic one is a debugging superpower.

### Non-deterministic bugs

The goal is not a clean repro but a **higher reproduction rate**. Loop the trigger 100x, parallelise, add stress, narrow timing windows, inject sleeps. A 50%-flake bug is debuggable; 1% is not, so keep raising the rate until it is debuggable.

### When you genuinely cannot build a loop

Stop and say so explicitly. List what you tried. Ask the user for: (a) access to whatever environment reproduces it, (b) a redacted captured artifact (HAR file, log dump, core dump, screen recording with timestamps), or (c) permission to add temporary instrumentation. Do **not** proceed to hypothesise without a loop.

### Completion criterion: a tight loop that goes red

Phase 1 is done when you can name **one command** (a script path, a test invocation, a curl) that you have **already run at least once** (show the invocation and its redacted output), and that is:

- [ ] **Red-capable**: drives the actual bug code path and asserts the **user's exact symptom**, going red on this bug and green once fixed.
- [ ] **Deterministic**: same verdict every run (or a pinned, high reproduction rate for flaky bugs).
- [ ] **Fast**: seconds, not minutes.
- [ ] **Agent-runnable**: runnable unattended unless a human trigger is genuinely unavoidable.

If you catch yourself reading code to build a theory before this command exists, **stop: jumping straight to a hypothesis is the exact failure this skill prevents.** No red-capable command, no Phase 2.

## Phase 2: Reproduce + minimise

Run the loop. Watch it go red as the bug appears.

Confirm:

- [ ] The loop produces the failure mode the **user** described, not a different failure nearby. Wrong bug = wrong fix.
- [ ] The failure reproduces consistently across runs (or at a high enough rate to debug against).
- [ ] You captured the exact symptom (error message, wrong output, timing) so later phases can verify the fix.

### Minimise

Once it is red, shrink the repro to the **smallest scenario that still goes red**. Cut inputs, callers, config, data, and steps **one at a time**, re-running the loop after each cut, and keep only what is load-bearing for the failure.

Done when **every remaining element is load-bearing**: removing any one of them makes the loop go green. Do not proceed until you have reproduced **and** minimised.

## Phase 3: Hypothesise

Generate **3-5 ranked hypotheses** before testing any of them. Single-hypothesis generation anchors on the first plausible idea.

Each hypothesis must be **falsifiable**: state the prediction it makes.

> Format: "If `<X>` is the cause, then `<changing Y>` will make the bug disappear / `<changing Z>` will make it worse."

If you cannot state the prediction, the hypothesis is a vibe: discard or sharpen it.

State the ranked list concisely, then start testing from #1 immediately — pause for user input only if a probe is destructive, slow/costly, or requires environment access you lack.

## Phase 4: Instrument

Each probe must map to a specific prediction from Phase 3. **Change one variable at a time.**

Tool preference:

1. **Debugger / REPL inspection** if the env supports it. One breakpoint beats ten logs.
2. **Targeted logs** at the boundaries that distinguish hypotheses.
3. Never "log everything and search through it later".

**Tag every debug log** with a unique prefix, e.g. `[DEBUG-a4f2]`. Cleanup at the end becomes a single search. Untagged logs survive; tagged logs die.

**Attack the premise.** If two consecutive hypotheses or attempted fixes along the same line of reasoning fail, stop patching and question the shared assumption (wrong file/build/process, cached state, misread contract, or the symptom is downstream of a different system entirely).

**Perf branch.** For performance regressions, logs are usually wrong. Establish a baseline measurement (timing harness, profiler, query plan), then bisect. Measure first, fix second.

## Phase 5: Fix + regression test

Write the regression test **before the fix**, provided there is a **correct seam** for it.

A correct seam exercises the **real bug pattern** as it occurs at the call site. If the only available seam is too shallow (a unit test that cannot replicate the trigger chain), a test there gives false confidence.

**If no correct seam exists, that itself is the finding.** Note it and flag the architectural gap.

If a correct seam exists:

1. Turn the minimised repro into a failing test at that seam.
2. Run the new test against the unfixed code and confirm it fails with the **same symptom** (not a setup error or unrelated exception).
3. Apply the minimal fix.
4. Watch the regression test pass.
5. Re-run the Phase 1 feedback loop against the original (un-minimised) scenario.

## Phase 6: Cleanup

Required before declaring done:

- [ ] Original repro no longer reproduces (re-run the Phase 1 loop and show real passing output)
- [ ] Regression test passes (or absence of seam is documented)
- [ ] All `[DEBUG-...]` instrumentation removed (search the repo for the prefix)
- [ ] Throwaway harnesses deleted
- [ ] The confirmed root cause is stated clearly in your report (and commit/PR message if committing)
