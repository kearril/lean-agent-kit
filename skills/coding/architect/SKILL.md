---
name: architect
description: Design deep modules, clean seams, and minimal architecture before writing code.
disable-model-invocation: true
---

# Architect

Design **deep modules** with the **smallest complete change**: rich behaviour behind a small interface, placed at a clean seam, reusing what already exists before inventing anything new.

## 1. Reuse ladder (stop at the first rung that holds)

Before introducing a new module, abstraction, or dependency, check in order:

1. **Does it need to exist?** Skip unrequested options, configurability, and "for later" flexibility.
2. **Already in this codebase?** Reuse an existing helper, component, or pattern the way surrounding code uses it.
3. **Standard library or native platform feature?** Use it, unless the repo already standardises on its own wrapper.
4. **Already-installed dependency?** Use it. Never add a new dependency for a few lines of logic.
5. **Otherwise:** design the minimal deep module that solves the real problem.

## 2. Structural & dependency discipline

Core checks:

- **The deletion test**: imagine deleting the module. If complexity disappears, it was a pass-through. If complexity scatters across callers, it earns its keep.
- **The interface is the test surface**: callers and tests cross the same seam. If you have to test *past* the interface, the shape is wrong.
- **One adapter = hypothetical seam; two adapters = real seam**: do not add a port/interface unless at least two concrete adapters exist (typically production + test). Keep internal seams private.

Classify dependencies to decide how to deepen and test a module:

1. **In-process** (pure logic, in-memory state): merge freely and test directly through the interface; no adapter needed.
2. **Local-substitutable** (embedded DB, temp dir, in-memory FS): test against the local stand-in; keep the seam internal.
3. **Remote but owned** (your own services over a network): define a domain-specific **port** at the seam; inject transport in production and an in-memory fake in tests.
4. **True external** (third-party APIs): inject a domain-specific port and supply a mock adapter in tests.

When deepening shallow modules, **replace rather than layer** tests: delete obsolete unit tests on old shallow pieces once interface-level tests cover the behaviour.

## 3. Sketch two shapes before writing code

For any non-trivial change:

1. **Trace the impact first**: read every subsystem, caller, test, config, and export the change touches.
2. **Sketch two structurally distinct shapes** (types, signatures, module boundaries, and seams) — whole-shape alternatives, not minor tweaks to one design.
3. **Compare and pick** the shape where each piece of state has one owner, each task has one obvious path, and callers know the least about internals. If workarounds keep repeating around an existing boundary, propose redesigning that boundary instead of patching on top.
4. **Confirm conditionally**: if the user already settled the design in this conversation and the shape is unambiguous, state the chosen boundary briefly and proceed; otherwise present both sketches, key tradeoffs, and your recommendation, and wait for confirmation before editing code.

## Going deeper

For high-stakes or contested interface designs, read [design-it-twice.md](design-it-twice.md) to compare 3+ parallel subagent proposals under distinct design constraints (only when requested or confirmed by the user).
