# Design It Twice

When an interface or module boundary is high-stakes or contested, dispatch parallel subagents to explore radically different shapes before committing. Only trigger this multi-subagent exploration when explicitly requested or confirmed by the user.

## Process

### 1. Frame the problem space

Write a short problem framing covering:

- Constraints any new interface must satisfy
- Dependencies involved and their categories (see [tdd](../tdd/SKILL.md) §2)
- A rough illustrative sketch to ground the constraints (not a final proposal)

### 2. Spawn parallel subagents

Spawn 3+ read-only subagents in parallel, each with a fresh context window. Give every subagent the same technical brief (relevant file paths, coupling details, dependency categories from [tdd](../tdd/SKILL.md) §2, domain terminology, and what sits behind the seam), plus a **distinct design constraint**:

- **Subagent 1**: "Minimize the interface: aim for 1-3 entry points max. Maximise leverage per entry point."
- **Subagent 2**: "Maximise flexibility: support varied callers and extension cleanly." *(Used to expose extension trade-offs; Step 3 still filters speculative flexibility via the Reuse ladder.)*
- **Subagent 3**: "Optimise for the most common caller: make the default case trivial."
- **Subagent 4** *(if cross-seam I/O or remote services exist)*: "Design around ports & adapters for cross-seam dependencies."

Require each subagent to output:

1. Proposed interface (types, methods, params, invariants, ordering, error modes)
2. Concrete caller usage example
3. Complexity hidden behind the seam
4. Dependency and adapter strategy
5. Trade-offs: where leverage is strong and where it is thin

### 3. Present, compare, and recommend

Present the designs clearly, compare them along **depth**, **locality**, **seam placement**, and the Reuse ladder, and end with one firm recommendation (or a concrete hybrid) and why.
