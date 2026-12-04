---
name: grill-me
description: 'A relentless, structured interview to sharpen a plan, design, or decision before building. Use when requirements are ambiguous, multiple design tradeoffs are open, or the user wants their thinking stress-tested before writing code.'
disable-model-invocation: true
---

# Grill Me

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you have not heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round cleanly without decorative emojis:

```markdown
**Q1 — <question title>**
<question body, including options A/B/C when applicable>

**Recommendation:** <your recommended option or answer and brief rationale>

---

**Q2 — <question title>**
<question body>

**Recommendation:** <your recommended option or answer and brief rationale>
```

Tell the user they can reply `yes` (or "all good") to accept all recommendations in the round, or override specific items by number (e.g. `Q2: B`).

Keep the interview focused and convergent:

- **Do not nitpick reversible low-risk details**: pick sensible defaults for minor implementation details, mention them in your summary or recommendation, and reserve standalone questions for decisions that materially affect scope, behavior, architecture, or user experience.
- Each round reshapes the tree: settled decisions push the frontier outward and unblock downstream questions. Recompute the frontier and ask the next round. Never ask a question whose answer depends on another question still open in the same round.
- **Finding _facts_ is your job, never the user's.** When a frontier question needs a fact from the codebase, filesystem, or tools, dispatch a read-only subagent with a fresh context window to find it rather than asking the user. Do not block unrelated questions: only downstream questions wait for the subagent; ask the rest of the frontier now.

The session is done when the frontier is empty: every material branch visited and nothing left silently assumed. Summarize the settled decisions and wait for confirmation before acting.
