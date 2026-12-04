# Design It Twice

When an interface or module boundary is high-stakes or contested, use parallel subagents to explore radically different shapes before committing. Your first idea is rarely the best.

Uses the vocabulary in [SKILL.md](SKILL.md): **module**, **interface**, **seam**, **adapter**, **leverage**, **locality**.

## Process

### 1. Frame the problem space

Before spawning subagents, write a short user-facing problem framing covering:

- Constraints any new interface must satisfy
- Dependencies involved and their categories (see [deepening.md](deepening.md))
- A rough illustrative sketch to ground the constraints (not a final proposal)

State this brief framing to the user, then immediately dispatch the subagents in the same turn (do not pause for confirmation here).

### 2. Spawn parallel subagents

Spawn 3+ read-only subagents in parallel, each with a fresh context window. Give every subagent the same technical brief (relevant file paths, coupling details, dependency categories from [deepening.md](deepening.md), existing domain terminology, and what sits behind the seam), plus a **distinct design constraint**:

- **Subagent 1**: "Minimize the interface: aim for 1-3 entry points max. Maximise leverage per entry point."
- **Subagent 2**: "Maximise flexibility: support varied callers and future extension cleanly." *(Used to expose extension trade-offs; Step 3 still filters out speculative flexibility via the Reuse ladder.)*
- **Subagent 3**: "Optimise for the most common caller: make the default case trivial."
- **Subagent 4** *(if cross-seam I/O or remote services exist)*: "Design around ports & adapters for cross-seam dependencies."

Require each subagent to output:

1. Proposed interface (types, methods, params, invariants, ordering, error modes)
2. Concrete caller usage example
3. What complexity the implementation hides behind the seam
4. Dependency and adapter strategy
5. Trade-offs: where leverage is strong and where it is thin

### 3. Present, compare, and recommend

Present the designs clearly, then compare them along **depth** (leverage at the interface), **locality** (where change concentrates), **seam placement**, and the Reuse ladder (reject unrequested flexibility).

End with a firm recommendation — pick the strongest design (or a specific hybrid) and explain why. Do not leave the user with an unranked menu.
