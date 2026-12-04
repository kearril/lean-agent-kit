---
name: code-review
description: Two-axis code review (Standards & production risk vs. Spec alignment) across a commit range or working tree.
disable-model-invocation: true
---

# Code Review

Review changes along two independent axes reported side by side:

- **Standards**: documented repo conventions, production risk & caller impact, and clear structural smells.
- **Spec**: alignment with the originating issue, spec, or stated requirements.

## 1. Pin the diff scope

Use the fixed point the user supplied (commit SHA, branch, tag, `main`, `HEAD~5`, etc.). Otherwise default to `HEAD` for uncommitted work or the base branch for a feature branch if unambiguous; if unclear, ask.

- **Branch / commit range**: `git diff <fixed-point>...HEAD` and `git log <fixed-point>..HEAD --oneline`. Do not mix uncommitted edits unless requested.
- **Working tree / WIP**: `git diff HEAD`, plus `git ls-files --others --exclude-standard` (read every untracked file in full).

Verify the fixed point resolves (`git rev-parse <fixed-point>`) and that the diff or untracked list is non-empty before proceeding.

## 2. Identify spec and standards sources

- **Spec source** (first match wins): (1) issue/PR references in commit messages via available CLI (e.g. `gh`), (2) requirement or path given in conversation, (3) matching doc under `docs/` or `specs/`. If none exists, skip the Spec axis without blocking and note `"No spec available — Standards review only"` (unless the user explicitly asked for a spec check).
- **Standards sources**: find repo convention files (`AGENTS.md`, `CLAUDE.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, style guides).

## 3. Built-in Standards baselines

Apply these even when a repo documents no standards (documented repo standards always override generic heuristics; skip anything linters, formatters, or type-checkers already enforce):

- **Read beyond the diff**: whenever a signature, return value, or behavior changes, search for callers across the codebase to catch untouched files broken by the change.
- **Production risks**: check concrete bugs (empty/zero/boundary/timezone edge cases, broken callers), security or data-loss risks (missing trust-boundary validation, swallowed errors, partial writes), and scale risks relative to expected load (check-then-write races, N+1 queries, unbounded growth).
- **Structural smells**: flag clear maintainability problems (duplicated logic, speculative generality, leaky abstractions, tangled responsibilities) as labelled judgement calls with a concrete maintenance pain point.
- **No concrete case, no finding**: every bug, risk, or smell finding must cite a concrete input or failure scenario. Skip style taste and vague "consider..." filler.

## 4. Run the review

- **Fast path (trivial diff)**: if the change is small, localized (e.g. a single file / few lines), and was **not** authored by you in the current session, you may review both axes directly without spawning subagents.
- **Standard path (non-trivial diff or self-authored code)**: spawn read-only subagent(s) in parallel with fresh context windows so judgement stays isolated.

Pass to the **Standards subagent**:
- Exact diff command, untracked-file list (read in full), commit list (if range), and standards-source file paths.
- Section 3's rules verbatim, plus the brief: *"Review the diff (and untracked files in full) and search for broken callers outside the diff. Order findings by severity with file/hunk citations, separating hard standard/bug violations from judgement calls. Concise (~450 words for small diffs), never dropping concrete bugs or security/data-loss findings."*

Pass to the **Spec subagent** *(when a spec exists)*:
- Exact diff command, untracked-file list, commit list, and spec path/contents.
- Brief: *"Report (a) missing/partial requirements, (b) unrequested scope creep, and (c) requirements that appear misimplemented. Quote the spec line for each finding. Concise (~400 words for small diffs), without dropping real gaps."*

## 5. Aggregate

Present `## Standards` and `## Spec` separately without merging or reranking across axes. End with a one-line summary: total findings per axis and the worst issue within each axis (if any).
