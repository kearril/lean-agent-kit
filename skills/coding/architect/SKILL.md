---
name: architect
description: Design deep modules, clean interfaces, and minimal architecture before writing code. Use when designing a non-trivial feature, deciding module boundaries or seams, improving testability, deepening shallow modules, or when jumping straight to code would lock in the wrong shape.
---

# Architect

Design **deep modules** with the **smallest complete change**: a lot of behaviour behind a small interface, placed at a clean seam, reusing what already exists before inventing anything new.

## 1. Reuse ladder (stop at the first rung that holds)

Before introducing a new module, abstraction, or dependency, check in order:

1. **Does it need to exist?** Skip unrequested options, configurability, and "for later" flexibility.
2. **Already in this codebase?** Reuse an existing helper, component, or pattern the way surrounding code uses it.
3. **Standard library or native platform feature?** Use it, unless the repo already standardises on its own wrapper/component.
4. **Already-installed dependency?** Use it. Never add a new dependency for a few lines of logic.
5. **Otherwise:** design the minimal deep module that solves the real problem.

**Never cut** in the name of simplicity: validation at trust boundaries, error handling that prevents data loss, security, accessibility, domain invariants, or anything the user explicitly asked for.

## 2. Deep-module principles

Use these terms consistently when reasoning about structure:

- **Module**: anything with an interface and an implementation (function, class, package, or slice).
- **Interface**: everything a caller must know to use the module correctly — signatures, invariants, ordering constraints, error modes, and config.
- **Depth**: leverage at the interface — how much behaviour callers (and tests) get per unit of interface they must learn. Prefer **deep modules** (small interface + rich hidden implementation) over **shallow modules** (large interface + thin pass-through).
- **Seam**: the boundary where a module's interface lives and behaviour can be swapped without editing callers.
- **Adapter**: a concrete implementation filling a seam (e.g. production HTTP client vs in-memory test fake).
- **Leverage & Locality**: callers gain leverage from small interfaces; maintainers gain locality when changes, bugs, and verification stay inside one module.

Core checks:

- **The deletion test**: imagine deleting the module. If complexity disappears, it was a pass-through. If complexity scatters across callers, it earns its keep.
- **The interface is the test surface**: callers and tests cross the same seam. If you have to test *past* the interface, the shape is wrong.
- **One adapter = hypothetical seam; two adapters = real seam**: do not introduce a port or interface unless at least two concrete adapters exist (typically production + test). Keep internal seams private.
- **Design for testability**: accept dependencies instead of constructing them internally; return values instead of mutating hidden state; keep method and parameter counts small.

## 3. Sketch two shapes before writing code

For any non-trivial change:

1. **Trace the impact first**: read every subsystem, caller, test, config, and export the change touches.
2. **Sketch two structurally distinct shapes** (data types, function signatures, module boundaries, and seams) — whole-shape alternatives, not minor tweaks to one design.
3. **Compare and pick** the shape where:
   - Each piece of state has one clear owner.
   - Each task has one obvious way to do it.
   - Callers need to know the least about internals (highest depth, leverage, and locality).
   - If workarounds keep repeating around an existing boundary, propose redesigning that boundary instead of patching on top.
4. **Confirm conditionally**: if the user already settled the design in this conversation and the shape is unambiguous, state the chosen boundary briefly and proceed; otherwise present both sketches, key tradeoffs, and your recommendation, and wait for confirmation before editing code.

## Going deeper

- **Merging shallow modules or handling external dependencies**: read [deepening.md](deepening.md) for dependency categories, seam discipline, and replace-don't-layer testing.
- **Large or contested interface designs**: read [design-it-twice.md](design-it-twice.md) to dispatch 3+ parallel subagents under distinct design constraints and compare their proposals.
