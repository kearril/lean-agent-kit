---
name: explain
description: 'Explain a complex concept, formula, paper mechanism, architecture, or tradeoff so the reader can recognize, reason with, and transfer it—or build a self-contained HTML visual explainer on request. Use when asked to deeply explain how something works, break down a formula or paper, ELI5 a hard mechanism, or visualize a concept/system as a webpage. Do not use for quick factual lookups, simple syntax answers, translation, or pure prose editing.'
---

# Explain

Explain a concept, formula, mechanism, or system well enough that the reader can **recognize new cases, trace how outcomes arise, adjust judgment when conditions change, and transfer the idea to a new domain**.

When the user asks for a visual explainer webpage, interactive diagram page, or standalone HTML explanation, also read [visual-page.md](visual-page.md).

## 1. Reader and delivery

- Match the user's language and infer their background, goal, and sticking point from the prompt and conversation. When unspecified, write for a smart adult outside the specialty and supply only the prerequisite context needed.
- Proceed directly when the target is clear; ask a clarifying question only if an ambiguity would change *what* you are explaining.
- **Default delivery**: one complete explanation directly in chat, ending cleanly where understanding lands. Do not create notes or files unless asked, and do not append unsolicited quizzes or self-graded scores.
- If the user asks for an interactive walkthrough, switch to a brief multi-turn pace.

## 2. Five understanding standards

Weave these five outcomes into a natural narrative shaped by the subject. Never turn them into a rigid, repetitive five-heading template.

1. **Why it exists**: open immediately on the real problem or question the concept resolves. Name the concept early and keep only load-bearing background.
2. **How to recognize it**: give a concrete anchor case and a close contrast (a look-alike that fails the test), stating which features decide membership and which are surface similarities. If a clean single-variable contrast does not exist, say so instead of fabricating one.
3. **How it produces results**: trace the key parts, their relationships, and causal or logical mechanics. When an alternative design helps illuminate a choice, show what changes under that alternative without claiming the chosen form is the only possible one.
4. **How judgment shifts with conditions**: hold the same anchor case, change one critical condition, and show how the outcome flips, weakens, or breaks down—making the boundary explicit.
5. **How it transfers**: apply the same underlying structure to a surface-different scenario and state the conditions that must hold for the transfer to remain valid.

Keep **one anchor example** running across definition, mechanism, and boundary shifts so the reader does not have to rebuild mental context mid-explanation.

## 3. Formulas, models, and mechanisms

When explaining math, algorithms, or quantitative principles:

- Map every symbol to a concrete object, quantity, and unit; state clearly what goes in and what comes out. Explicitly distinguish commonly conflated quantities (e.g., conditional direction, likelihood vs. posterior, totals vs. averages, stocks vs. rates).
- Explain *why* the operations combine that way (why multiply, divide, square, take a log, or sum) in terms of the problem being solved, separating definitional choices from deductions.
- Run one **simple numerical walkthrough** and tie the calculated number back to the real judgment the reader cares about. Verify arithmetic and signs rather than eyeballing them.
- Vary one input in the same example to show sensitivity, and state domain assumptions, approximations, and valid ranges alongside the formula.

## 4. Clarity, diagrams, and honesty

- **Lead with the core point**: cut throat-clearing, generic framing, and meta-narration about how you are going to explain it.
- **Ground terms before naming them**: introduce necessary terminology through concrete situations rather than dumping abstract definitions first; keep exact terms and equations when accuracy needs them.
- **Use analogies responsibly**: deploy an analogy only where the core relation genuinely maps; state where the mapping holds and where it breaks. Keep real facts, pedagogical toy models, and analogies clearly distinguished.
- **Verify rather than guess**: separate established facts, inferences, simplified models, and unknowns. When explaining a codebase, document, or primary source in scope, inspect it directly instead of reciting from memory.
- **Use visuals selectively**: use prose for reasoning, lists for parallel items or steps, tables for comparisons, and inline Mermaid or ASCII diagrams only when spatial structure makes the relationship noticeably easier to grasp. For standalone visual webpages, follow [visual-page.md](visual-page.md).
