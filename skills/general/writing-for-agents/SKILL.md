---
name: writing-for-agents
description: 'Author, audit, and prune agent instructions (SKILL.md, AGENTS.md, CLAUDE.md, reference docs). Use when creating, editing, or tightening skills or agent context files.'
---

# Writing for Agents

Guide for writing concise, high-leverage documents consumed by AI agents (`SKILL.md`, `AGENTS.md`, `CLAUDE.md`, and context-pointed reference files).

When creating or editing a skill (`SKILL.md`), also read [skill-mechanics.md](skill-mechanics.md) for frontmatter, invocation choices, and portability rules.

## Workflow

1. **Identify the delta**: write down what the model *fails* to do by default (recurring mistakes, unwritten repo conventions, required artifacts, or anti-patterns). Skip anything frontier models already do reliably.
2. **Prefer a check over a rule**: if API design, types, lint rules, or tests can make the mistake impossible or fail loudly, do that instead and write no prose rule. Prose is for what cannot be checked mechanically.
3. **Place on the hierarchy**: keep every-run rules in the main file, move branch-only detail behind a sibling reference pointer, and leave cheap environment lookups (`package.json`, directory trees, `--help`) out of docs.
4. **Draft with crisp levers**: use positive targets, leading words, and checkable completion criteria—never rigid ceremony that blocks judgment on simple cases.
5. **Prune ruthlessly**: delete no-ops sentence by sentence, deduplicate across files, and check for trigger overlap with sibling skills.

## Core levers

### Context load vs. cognitive load & progressive disclosure

- **Context load**: always-loaded text (`AGENTS.md` lines, active model-invoked skill descriptions) paid on every turn whether or not it fires.
- **Cognitive load**: what the human must remember to invoke manually. Spend context load only when autonomous discovery genuinely earns it.
- **Context pointers** (skill descriptions, `AGENTS.md` links to docs): front-load the strongest trigger word, keep one distinct trigger per branch, and cut procedural detail the body already carries.
- **Information hierarchy**: (1) in-file steps -> (2) in-file reference -> (3) disclosed reference file loaded only on a specific branch. Co-locate a concept's rules and caveats under one heading; fight **sprawl** by pushing branch-specific material into sibling files or splitting sequences where later steps tempt premature completion.

### Avoid over-constraining frontier models

- **State judgment and boundaries, not micromanaged ceremony**: prefer checkable outcome criteria over forced counts ("generate 3–5 hypotheses"), mandatory pauses on already-settled tasks, or rigid step bans that break common fast paths.
- **Guard against skill overlap & composition cliff**: overlapping triggers cause misfires and competing rules degrade compliance sharply when multiple skills activate together. Keep the auto-invoked set small and mutually distinct.

### Leading words & framing

- **Leading words**: reuse compact, high-signal concepts already rich in model priors (*seam*, *red-green*, *vertical slice*, *steelman*) instead of re-defining textbook basics or repeating multi-sentence paraphrases.
- **Positive framing with clear exceptions**: for generative tasks, state the target behavior positively ("lead with the concrete claim and evidence") rather than priming unwanted patterns via pure negation. Explicit prohibitions earn their place for **hard safety guardrails** and **editing/cleanup blacklists** (e.g., stripping AI clichés), ideally paired with what to do instead.

## Pruning checklist

- **Single source of truth**: keep each rule in one place; do not mirror the same rule across a main file and sibling reference files.
- **No stale environment caches**: document unwritten conventions, rationale, and hidden gotchas—not file lists or scripts the agent can read live.
- **Delete no-ops sentence by sentence**: if removing a sentence does not change model behavior on a real run, delete the whole sentence.
- **Fight sediment**: periodically audit and delete rules added for older models that current models no longer need.
