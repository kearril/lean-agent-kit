---
name: handoff
description: Capture the current session's state, decisions, and next steps into a handoff document plus a copy-ready kickoff prompt for a fresh session or another agent client.
argument-hint: 'What will the next session focus on?'
disable-model-invocation: true
---

# Handoff

Write a handoff document that transfers **state and intent** so a fresh session—or the user returning later in another client—can resume without re-deriving context. Write for transferability, not as a chronological transcript of the conversation.

## 1. Scope and destination

- If the user passed focus instructions or arguments, weight the document toward that next-session goal and trim anything that does not serve it.
- **Default location**: save to the OS temporary directory (`%TEMP%` on Windows; `${TMPDIR:-/tmp}` on Unix/macOS) as `<topic>-handoff-<YYYYMMDD>.md`, so the current workspace stays clean. If the user explicitly specifies a path, save there instead.
- **Do not duplicate existing artifacts**: reference existing files, specs, plans, diffs, reports, commits, or URLs by exact path or link instead of copying their contents.
- **Redact secrets**: never write API keys, tokens, passwords, private keys, or sensitive personal data into the handoff file—note where they live (e.g., env var or config path) instead.

## 2. What to include (menu, not a rigid checklist)

Choose only the sections that carry information a fresh session would otherwise lose or waste time rediscovering, ordered to serve the handoff:

- **Objective & next-session focus**: what this work is ultimately for, and what the immediate next session should accomplish.
- **Current state**: what is settled vs. still open. Explicitly distinguish **verified facts** (observed in files, tests, or tool output) from **assumptions or hypotheses**.
- **Decisions & rationale**: key choices made and *why*, including rejected alternatives so the next agent does not revisit dead ends.
- **Code, git & test state** *(when coding)*: branch/commit status, dirty or unpushed work, affected modules/files, and exact test/verification status (especially pre-existing or deliberately broken failures).
- **Environment & gotchas**: non-obvious setup, required services, version constraints, surprises, or constraints the next session must respect.
- **Open questions & risks**: unresolved decisions or blockers waiting on input.
- **References**: exact paths/URLs to relevant artifacts, docs, or upstream sources.
- **Next actions**: concrete starting point and ordered next steps.
- **Suggested skills**: relevant skills the next session should load, with a one-line reason each.

## 3. Deliver the handoff and kickoff prompt

After saving the file, report in your reply:

1. The resolved absolute path to the handoff file.
2. A **copy-ready kickoff prompt** (3–5 concise lines in a fenced code block) that points the next agent to the handoff file, states the immediate focus, and names any key constraint—so the user can paste it straight into a fresh session or another client.
