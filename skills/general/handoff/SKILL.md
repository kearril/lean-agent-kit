---
name: handoff
description: Capture current session state, decisions, and next steps into a handoff file plus a copy-ready kickoff prompt for a fresh session or another agent client.
argument-hint: 'What will the next session focus on?'
disable-model-invocation: true
---

# Handoff

Write a handoff document that transfers **state and intent** so a fresh session—or the user returning later in another client—can resume without re-deriving context. Write for transferability, not as a chronological transcript.

## 1. Scope, verification & destination

- If the user passed focus arguments, weight the document toward that next-session goal and trim unrelated details.
- **Verify live state before writing**: when recording git branch/commits, dirty or untracked files, or test status, run quick read-only checks instead of relying on compressed conversation memory.
- **Default location**: resolve the real absolute path of the OS temporary directory (Windows: `$env:TEMP` / `%TEMP%`; Unix/macOS: `${TMPDIR:-/tmp}`) and save as `<topic>-handoff-<YYYYMMDD-HHMM>.md` so the workspace stays clean and same-day handoffs never overwrite each other. If the user specifies a path (or wants persistence across OS reboots), save there instead.
- **Absolute references, no duplication**: record the workspace root directory and reference existing files, specs, plans, diffs, commits, or URLs by **exact absolute path** or URL rather than copying their contents.
- **Redact secrets**: never write API keys, tokens, passwords, private keys, or sensitive personal data—note where they live (env var or config path) instead.

## 2. What to include (menu, not a rigid checklist)

Include only sections carrying state a fresh session would otherwise lose:

- **Objective & next-session focus**: what the work is for and what the next session should accomplish first.
- **Current state**: settled vs. open items, explicitly distinguishing **verified facts** (observed in files/tool output) from **assumptions or hypotheses**.
- **Decisions & rationale**: key choices made and *why*, including rejected alternatives so the next session does not revisit dead ends.
- **Workspace, code & test state** *(when coding)*: workspace root, branch/commit status, unpushed or dirty files, affected modules, and exact test/verification status (noting any pre-existing failures).
- **Environment & gotchas**: non-obvious setup, services, version constraints, or traps to respect.
- **Open questions & risks**: unresolved decisions or blockers waiting on input.
- **References**: exact absolute paths or URLs to relevant docs, artifacts, or upstream sources.
- **Next actions**: concrete starting point and ordered next steps.
- **Suggested skills**: only skills that actually exist in the target environment, with a one-line reason each.

## 3. Deliver the handoff and kickoff prompt

After saving the file, report in your reply:

1. The resolved absolute path to the handoff file.
2. A **copy-ready kickoff prompt** (3–5 concise lines in a fenced code block) pointing the next agent to the handoff file's absolute path, stating the immediate focus, and noting key constraints—written without client-specific slash-command assumptions so it pastes cleanly into any agent client.
