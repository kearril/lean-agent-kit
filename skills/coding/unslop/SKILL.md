---
name: unslop
description: Cut AI tells from prose and remove redundant bloat from code without changing behavior. Use when cleaning up a diff, PR description, docs, comments, or over-engineered code.
disable-model-invocation: true
---

# Unslop

Remove AI-generated bloat from code and prose while preserving behavior and meaning. Prefer deleting over adding.

## Code

Inspect the target files or diff and strip unnecessary complexity:

- **Subtract before adding**: remove dead code, unused exports, stale feature flags, and temporary compatibility shims instead of layering on top of them.
- **Replace reinvention with reuse**: replace hand-rolled utilities or boilerplate with existing repo helpers, standard library APIs, or native platform features when behavior is equivalent.
- **Cut speculative abstractions**: inline single-use helpers, pass-through wrappers, and premature interfaces that hide nothing and serve no second caller.
- **Cut defensive noise**: remove redundant null/type checks or try-catch blocks for invariants already guaranteed by types or callers; keep checks at genuine system boundaries.
- **Fix lazy type escapes**: replace ungrounded casts (`as any`, `!`, bare lint/type ignores) with honest types or real narrowing.
- **Cut narrating comments**: delete comments that restate what the next line does, changelog-style comments, and section banners. Keep only comments that explain non-obvious constraints or *why*.
- **Never cut**: never strip trust-boundary validation, error handling that prevents data loss, security checks, accessibility, or anything the user explicitly asked for.
- **Verify zero regression**: after every cleanup pass, run the relevant tests, type-check, and linter to prove behavior is unchanged.

## Prose (Docs, Comments, Commit Messages, PR Descriptions)

Scan for the patterns below, then rewrite. Preserve meaning and match the intended tone.

- No trailing `-ing` phrases that add no fact ("highlighting...", "ensuring...").
- No vague attributions ("experts believe"). Name the source or delete.
- No AI vocabulary: `additionally`, `crucial`, `delve`, `enhance`, `foster`, `landscape`, `pivotal`, `showcase`, `testament`, `underscore`, `vibrant`.
- Say "is" or "has", not "serves as", "stands as", "boasts", or "features".
- No "not just X, but Y". State the point directly.
- Don't force ideas into threes.
- One name per thing. Repeat it instead of cycling synonyms.
- No "from X to Y" unless X and Y sit on a real scale.
- No em dashes, en dashes, or hyphens used as dashes, and no parentheses in their place. Use a period or a comma.
- A colon goes before a list or an example, never mid-sentence as a connector.
- Don't bold every proper noun or acronym.
- No bold label and colon that restates its line ("**Performance:** Performance improved..."). A bold lead-in that ends in a period and adds new detail is fine.
- Sentence case headings, no decorative emojis, straight quotes.
- No chatbot phrases ("I hope this helps!", "Let me know if...") or praise/agreement openers. Respond directly.
- Cut filler ("in order to" -> "to"; delete "it is important to note that"). One hedge at most: "may".
- No generic conclusions. State specific plans or facts.
- No abstract metaphor nouns (`substrate`, `wedge`, `vector`, `nexus`, `primitive`, `harness`, `surface`, `scaffolding`, `paradigm`, `ratchet`, `north star`, `flywheel`). Use the concrete word.
- Say what it does, not how it feels. Name the mechanism or the number. Cut any sentence that could appear unchanged in another project's docs.
- One idea per sentence; active voice; use the plain word ("use", not "utilize" or "leverage"); cut adverbs or pick a stronger verb.
- No metaphor, aphorism, personified code, or figurative verb where a literal phrase exists.
