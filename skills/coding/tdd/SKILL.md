---
name: tdd
description: Test-driven development through public seams using vertical red-green-refactor slices.
disable-model-invocation: true
---

# Test-Driven Development

Build behaviour through **red -> green -> refactor** vertical slices tested at public seams.

## 1. Establish seams first

A **seam** is the public boundary where callers observe behaviour without reaching into internals. Write tests at seams so they read like specifications and survive refactors.

Before writing tests, state the seam(s) under test and what each covers or misses. If the seam is already settled and unambiguous, state it briefly and proceed; if multiple reasonable seams exist, confirm with the user first.

## 2. Test boundaries & mocking

Mock or swap with an in-memory fake at **system boundaries only**:

- **Third-party APIs**: mock at an injected port.
- **Your own remote services across a network**: inject a port (production transport vs. in-memory fake).
- **Databases & filesystems**: prefer a local test stand-in (embedded DB, temp dir, in-memory FS) before mocking.
- **Time & randomness**: inject clock/RNG boundaries.
- **Never mock** in-process modules, classes, or pure helpers you own.

**Prefer domain-specific ports over generic pass-through clients**: expose explicit operations (e.g. `getUser`, `createOrder`) rather than a generic `request(endpoint, opts)` dispatcher so test doubles stay simple, typed, and free of conditional routing.

## 3. Anti-patterns to avoid

- **Implementation-coupled tests**: mocking internal collaborators, testing private helpers, or asserting via hidden internal state instead of the public interface.
- **Tautological assertions**: recomputing the expected value with the same logic as the code under test. Derive expected values from known-good literals, worked examples, or the spec.
- **Horizontal slicing**: writing all tests up front before any implementation. Bulk tests lock in imagined structure; work in **vertical slices** instead so each cycle informs the next.

## 4. Rules of the loop

- **Red before green**: write a failing test for the next small behaviour slice, confirm it fails for the right reason, then write only enough code to pass it.
- **Right-sized vertical slices**: keep each cycle to one cohesive behavioural slice (batch closely related assertions when build/test startup is slow, rather than paying full suite startup per trivial assertion).
- **Keep refactoring separate**: finish the red -> green slices before structural cleanup, and re-run the relevant suite after every refactor step.
