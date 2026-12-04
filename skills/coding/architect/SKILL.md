---
name: architect
description: Sketch types, signatures, and module structure before writing code, then stay aligned while implementation fills in. Use for non-trivial changes where jumping straight to code would lock in the wrong shape.
disable-model-invocation: true
---

# Architect

Before writing code, trace every system the change touches. Sketch two structurally distinct shapes for it (data types, function signatures, module boundaries) — whole-shape alternatives, not minor tweaks to one design.

Evaluate both candidates and pick the one where:

- Each piece of state has a single clear owner.
- Each task has one obvious way to do it.
- Callers need to know the least about internals.

If workarounds or patches keep repeating around an existing boundary, propose redesigning that boundary instead of adding another layer.

Present both sketches, the tradeoffs, and your recommended shape. Wait for the user's confirmation before implementing.
