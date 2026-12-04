---
name: unslop
description: Remove redundant bloat from code and AI tells from prose while preserving behavior and meaning.
disable-model-invocation: true
---

# Unslop

Remove AI-generated bloat from code and prose while preserving behavior and meaning. Prefer deleting over adding.

## Code

Scope strictly to the user-specified files or current diff by default — do not drift into refactoring unrelated legacy code.

Inspect the target files or diff and strip unnecessary complexity:

- **Subtract before adding**: remove dead code, unused exports, stale feature flags, and temporary compatibility shims instead of layering on top of them.
- **Replace reinvention with reuse**: replace hand-rolled utilities or boilerplate with existing repo helpers, standard library APIs, or native platform features when behavior is equivalent.
- **Cut speculative abstractions**: inline single-use helpers, pass-through wrappers, and premature interfaces that hide nothing and serve no second caller.
- **Cut defensive noise**: remove redundant null/type checks or try-catch blocks for invariants already guaranteed by types or callers; keep checks at genuine system boundaries.
- **Fix lazy type escapes**: replace ungrounded casts (`as any`, `!`, bare lint/type ignores) with honest types or real narrowing.
- **Cut narrating comments**: delete comments that restate what the next line does, changelog-style comments, and section banners. Keep only comments that explain non-obvious constraints or *why*.
- **Cut hack justifications**: never keep a comment that defends a workaround; later agents read it as precedent and copy the pattern. Fix the root cause when it is in scope; otherwise replace the comment with a short TODO naming the root cause, or a lint/type check.
- **Never cut**: never strip trust-boundary validation, error handling that prevents data loss, security checks, accessibility, domain invariants, or anything the user explicitly asked for.
- **Verify zero regression**: after every cleanup pass, run the relevant tests, type-check, and linter to prove behavior is unchanged.

## Prose (Docs, Comments, Commit Messages, PR Descriptions)

Edit text to remove AI patterns while preserving meaning, intended tone, and the target repository's existing style conventions (repo style overrides generic formatting rules below).

### Language-agnostic rules

- No vague attributions ("experts believe", "industry best practice"). Name the source or delete.
- No chatbot phrases ("I hope this helps!", "Let me know if...") or praise/agreement openers. Respond directly.
- No bold label and colon that restates its line ("**Performance:** Performance improved..."). A bold lead-in that ends in a period and adds new detail is fine.
- Don't bold every proper noun or acronym. No decorative emojis.
- Don't force ideas into threes. One name per thing; repeat it instead of cycling synonyms.
- No generic conclusions. State specific plans or facts.
- Say what it does, not how it feels. Name the mechanism or the number. Cut any sentence that could appear unchanged in another project's docs.
- One idea per sentence; active voice; cut adverbs or pick a stronger verb.
- Avoid abstract metaphor buzzwords (`substrate`, `wedge`, `vector`, `nexus`, `scaffolding`, `paradigm`, `ratchet`, `north star`, `flywheel`, or Chinese equivalents like `赋能`, `抓手`, `底座`, `闭环` used as filler). **Keep established engineering/domain terms** (e.g. `test harness`, `API surface`, `primitive type`, `leverage`) when used literally.
- For Chinese technical prose: cut filler openings and transitions (`值得注意的是`, `总而言之`, `不仅仅是……更是……`, `旨在……以实现……`), keep standard Chinese punctuation, and state facts directly.

### English-only rules

Apply these only when editing English text:

- No trailing `-ing` phrases that add no fact ("highlighting...", "ensuring...").
- No AI vocabulary: `additionally`, `crucial`, `delve`, `enhance`, `foster`, `landscape`, `pivotal`, `showcase`, `testament`, `underscore`, `vibrant`.
- Say "is" or "has", not "serves as", "stands as", "boasts", or "features".
- No "not just X, but Y". State the point directly.
- No "from X to Y" unless X and Y sit on a real scale.
- Avoid gratuitous em-dash asides; prefer periods, commas, or concise parentheses where genuinely helpful (e.g. acronyms, units, brief clarifications).
- Prefer sentence-case headings and straight quotes unless the repo uses another convention.
- Cut filler ("in order to" -> "to"; delete "it is important to note that") and avoid stacked hedges ("might potentially tend to").
- Use the plain word ("use", not "utilize" or "leverage" as a buzzword); no personified code or figurative verbs where a literal phrase exists.
