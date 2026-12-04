---
name: writing-for-agents
description: Reference for writing and refining documents that AI agents consume—skills (SKILL.md), AGENTS.md, CLAUDE.md, and context-pointed reference docs. Use when creating, editing, auditing, or pruning agent instructions and skills.
---

# Writing for Agents

Reference for authoring any document an agent consumes: a skill, an `AGENTS.md` / `CLAUDE.md`, or a reference file reached by a pointer. The packaging differs; the writing levers are the same, because predictable output comes from giving the agent a predictable *process*.

When creating or editing a skill (`SKILL.md`), also read [skill-mechanics.md](skill-mechanics.md) for frontmatter, invocation choices, portability, and router skills.

## Context pointers

A **context pointer** is a reference kept in the agent's active context that names out-of-context material and states when to load it. A skill's `description` is one; a line in `AGENTS.md` pointing to a doc is the same object. The pointer's *wording*, not its target, determines whether and how reliably the agent reaches the material. A must-have target behind a vague pointer is a variance bug: sharpen the pointer first, and inline the material only if sharpening fails.

A pointer does two jobs: state what the material is, and name the **branches** that should trigger reading it (each branch is a distinct case the document handles). Always-loaded pointers cost tokens and attention on every turn, so prune them harder than the body:

- **Front-load the leading word**: put the strongest trigger concept first.
- **One trigger per branch**: collapse synonyms that rename the same case; keep only genuinely distinct branches.
- **Cut identity the body already carries**: do not restate procedures inside the pointer.

## The two loads

Every document and pointer spends one of two budgets:

- **Context load**: the cost of always-loaded text in the agent's window (`AGENTS.md` lines, active skill descriptions) paid on every turn whether or not it fires.
- **Cognitive load**: the cost on the human to remember which documents exist and when to reach for each. Cognitive load is not automatically bad—it is the price of human agency; spend it where human judgment matters and remove it where it does not.

Material reached only through a pointer escapes context load for the cost of one pointer line; material with no pointer at all rides entirely on cognitive load.

## Information hierarchy

Documents combine **steps** (ordered actions the agent takes) and **reference** (definitions, rules, and facts consulted on demand). Decide where each piece belongs on the **information hierarchy**, ranked by how immediately the agent needs it:

1. **In-file step**: primary tier—what the agent executes in order.
2. **In-file reference**: consulted on demand inside the same file (a flat peer-set of review rules is normal, not a smell).
3. **Disclosed reference**: moved to a separate file behind a context pointer and loaded only when that branch fires (from a sibling file in the same skill folder to a shared external doc).

Push too little down and the top bloats; push too much and you hide material every run needs.

- **Progressive disclosure** moves branch-specific detail down the ladder to protect the top-level workflow. Branching is the cleanest test: inline what *every* run needs; put behind a pointer what only *some* branches need. When a document has steps, un-disclosed reference buries them and turns obedience into a coin flip.
- **Co-location** is the within-file companion: keep a concept's definition, rules, and caveats together under one heading so reading one part brings its neighbors with it. Scattering fragments one meaning across the file; duplication repeats it in multiple places.
- **Sprawl** happens when a document is simply too long even if every line is unique. Attention thins across excess length. Fix sprawl via the ladder: disclose branch reference behind pointers, or split by sequence/invocation.

## Steps and completion criteria

Every step should end on a **completion criterion** telling the agent when the step is genuinely done:

- **Clarity**: vague bounds ("understanding reached") invite **premature completion**, because visible downstream steps pull attention toward *being done*. Defend in order: tighten the bound first (cheap and local); only when a criterion is irreducibly fuzzy and you observe rushing, hide later steps across a real context boundary (a handoff or subagent dispatch—an inline helper keeps later steps in context).
- **Demand**: stronger wording drives thorough **legwork** without adding extra steps ("every modified caller accounted for" vs. "list the changes"). Demand applies to reference documents too ("every rule checked").

The strongest criteria are both checkable and exhaustive.

## When to split

Splitting one document into two spends either context load or cognitive load, so split only when the cut earns its keep:

- **By sequence**: split a multi-step pipeline when later steps tempt the agent to rush earlier ones.
- **By invocation** (skill-specific): see [skill-mechanics.md](skill-mechanics.md).

## Leading words and positive framing

A **leading word** is a compact, well-established concept already rich in model priors (*seam*, *red-green*, *steelman*, *tracer bullet*). Repeated as a token rather than re-explained as a paragraph, it anchors behavior cheaply. Prefer existing high-signal terms before coining new ones; coined terms pay definition tokens for what pretrained terms give free.

Hunt for repeated phrases that collapse into one leading word:

- "fast, deterministic, low-overhead" -> *tight* (a *tight* feedback loop).
- "a test you trust to fail on the bug" -> *red* (the loop goes *red*, or it does not).

**Avoid pure negation**: steering by prohibition activates the forbidden pattern in context ("do not write generic filler" primes generic filler). State the **positive target behavior** first ("lead with the concrete claim and evidence"). Reserve explicit prohibitions for hard guardrails that cannot be phrased positively, and pair them with what to do instead.

## Pruning

- **Single source of truth**: keep each rule in one authoritative place. Duplication costs tokens, drifts over time, and artificially inflates a rule's weight.
- **Do not cache cheap environment lookups**: repo scripts, directory trees, config files, and `--help` output are already live sources of truth. Document what the environment cannot confess—unwritten conventions, design rationale, and non-obvious gotchas—not a stale copy of `package.json` or file listings.
- **Fight sediment**: check every line for live relevance. Adding feels safe and deleting feels risky, so unpruned docs accumulate dead layers. Short documents stay accurate.
- **Delete no-ops sentence by sentence**: an instruction the model already follows by default pays context load to change nothing. Judge no-ops against actual model behavior; when a sentence adds no delta, delete the whole sentence rather than trimming a few words. When a leading word is too weak to shift default behavior (*be thorough*), replace it with a sharper one (*exhaustive*, *relentless*) or cut it.
