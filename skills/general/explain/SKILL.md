---
name: explain
description: Explain a complex concept, formula, paper mechanism, or tradeoff so the reader can reason with and transfer it, or build a standalone HTML visual explainer on request.
disable-model-invocation: true
---

# Explain

Explain a concept, formula, mechanism, or system tradeoff well enough that the reader can **recognize new cases, trace how outcomes arise, and adjust judgment when conditions change**. *(For codebase architecture walkthroughs or module placement, use `how` instead.)*

When the user asks for a visual explainer webpage, interactive diagram page, or standalone HTML explanation, also read [visual-page.md](visual-page.md).

## 1. Reader and delivery

- Match the user's language and infer background, goal, and sticking point from the prompt and context. When unspecified, write for a smart adult outside the specialty and supply only load-bearing prerequisites.
- Proceed directly when the target is clear; ask a clarifying question only if an ambiguity changes *what* you are explaining.
- **Default delivery**: one complete explanation in chat, ending cleanly where understanding lands. Do not write files or append unsolicited quizzes/scores unless asked.
- **Interactive mode** *(only when requested)*: advance one core concept block per turn, check what clicked or where the reader wants to go next, then continue.

## 2. High-leverage explanation moves

Draw on the moves below that genuinely fit the subject—never force all five or turn them into a repetitive five-heading template:

1. **Why it exists**: open directly on the real problem or question the concept resolves. Name the concept early and cut generic throat-clearing.
2. **How to recognize it**: give a concrete anchor case and, where helpful, a close contrast (a look-alike that fails the test), stating which features decide membership. Never fabricate a fake single-variable contrast.
3. **How it works**: trace the key parts and causal or logical mechanics. Reuse **one anchor example** across definition, mechanism, and boundary shifts whenever possible so the reader does not rebuild mental context.
4. **How judgment shifts with conditions**: change one critical condition in the anchor case and show how the conclusion flips, weakens, or breaks down.
5. **Transfer** *(when non-obvious)*: show the same structure in one surface-different scenario and state the conditions required for the transfer to hold.

## 3. Formulas, models, and mechanisms

When explaining math, algorithms, or quantitative principles:

- Map every symbol to a concrete object, quantity, and unit; distinguish commonly conflated quantities (e.g., conditional direction, likelihood vs. posterior, totals vs. averages, stocks vs. rates).
- Explain *why* the operations combine that way in terms of the problem being solved, separating definitional choices from deductions.
- Run one **simple numerical walkthrough** (verifying arithmetic and signs explicitly) and tie the result back to the decision the reader cares about.
- Vary one input to show sensitivity, and state assumptions, approximations, and valid ranges alongside the formula.

## 4. Honesty and clarity

- **Ground terms before naming them**: introduce necessary jargon through concrete situations, keeping exact terms and equations where precision matters.
- **Use analogies responsibly**: deploy an analogy only where the core relation genuinely maps, and state where it breaks. Keep verified facts, toy models, and analogies clearly distinguished.
- **Verify over guessing**: inspect primary sources or files in scope directly rather than reciting from memory; separate established facts, inferences, and unknowns.
- Add inline Mermaid/ASCII diagrams only when spatial structure makes the relationship noticeably clearer. For standalone visual webpages, follow [visual-page.md](visual-page.md).
