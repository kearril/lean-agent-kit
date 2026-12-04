---
name: code-review
description: 'Review changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standards (documented repo conventions, production risk and caller-impact checks, plus a code-smell baseline) and Spec (alignment with the originating requirements). Runs both axes in parallel subagents and reports them side by side. Use when the user wants to review a branch, PR, work-in-progress changes, or asks to "review since X".'
---

# Code Review

Two-axis review of the changes since a fixed point the user supplies:

- **Standards**: does the code conform to this repo's documented coding standards, avoid production regressions, and maintain sound engineering hygiene?
- **Spec**: does the code faithfully implement the originating issue, spec, or stated requirements?

Both axes run as **parallel subagents** with fresh context windows so they do not pollute each other's judgement, then this skill aggregates their findings side by side.

## Process

### 1. Pin the fixed point

Use whatever fixed point the user supplied (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they did not specify one, default to `HEAD` for uncommitted work or the base branch for a feature branch if unambiguous; otherwise ask.

Pick the exact diff scope cleanly:

- **Branch / commit range review** (comparing committed changes against a base ref): use `git diff <fixed-point>...HEAD` and list commits with `git log <fixed-point>..HEAD --oneline`. Do not mix dirty working-tree edits unless the user asked to include WIP.
- **Working-tree / WIP review** (`HEAD` or uncommitted changes): use `git diff HEAD`, list untracked files with `git ls-files --others --exclude-standard`, and require subagents to read the full contents of every untracked file.

Before spawning subagents, verify the fixed point resolves (`git rev-parse <fixed-point>`) and that at least one of the diff or untracked-file list is non-empty. Fail fast here rather than inside subagents.

### 2. Identify the spec source

Look for the originating requirements, in this order:

1. Issue or PR references in commit messages (`#123`, `Closes #45`, etc.), fetched via available CLI tools (e.g. `gh`) if accessible.
2. A file path or requirement description the user supplied in the conversation.
3. A spec or design doc under `docs/` or `specs/` matching the branch name or feature.
4. If no spec source is found, do **not** block routine reviews with an extra turn: skip the **Spec** subagent, proceed with the **Standards** review, and note `"No spec available — Standards review only"` in the final report (if the user explicitly asked for a spec compliance check, ask for the spec path first).

### 3. Identify the standards sources

Search the repo for files that document how code should be written (`AGENTS.md`, `CLAUDE.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, style guides, etc.).

On top of whatever the repo documents, the Standards axis always carries two built-in baselines that apply even when a repo documents nothing:

1. **Production risk & caller-impact check**:
   - **Read beyond the diff**: whenever a signature, return value, or behavior changes, search for every caller across the codebase to catch untouched files broken by the change.
   - **Real failure modes**: check for concrete bugs (empty/zero/boundary/timezone edge cases, broken callers), security or data-loss risks (missing trust-boundary validation, swallowed errors, partial writes), and scale risks relative to expected load (check-then-write races, N+1 queries, unbounded growth).
   - **No concrete case, no finding**: every bug, risk, or smell finding must name a concrete input or scenario and what goes wrong. Skip vague style taste and "consider..." filler.

2. **Smell baseline** (Fowler, _Refactoring_, ch. 3). Two rules bind it:
   - **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
   - **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Skip anything automated tooling (linters, formatters, type-checkers) already enforces.

Match these smells against the diff (*what it is* → *how to fix*):

- **Mysterious Name**: a function, variable, or type whose name does not reveal what it does or holds. → rename it; if no honest name comes, the design is murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape and call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism or one shared map.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec does not have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller should not depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it and call the real target directly.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop inheritance and use composition.

### 4. Spawn subagents in parallel

Spawn the read-only subagent(s) together with fresh context windows and collect their reports.

**Standards subagent prompt** must include:

- The exact diff command, the untracked-file list (instructing it to read their full contents if present), and the commit list (if reviewing a commit range).
- The list of standards-source files found in step 3, **plus the production risk check and smell baseline from step 3** pasted in full (the subagent has no other access to it).
- The brief: "Review the diff (and any untracked files in full) and search for callers outside the diff whenever a signature, return value, or behavior changes. Report, ordered by severity and citing file/hunk: (a) violations of documented standards (cite file + rule); (b) concrete bugs, security/data-loss risks, broken callers outside the diff, or scale issues; and (c) baseline smells (name the smell and quote the hunk). Every finding outside a hard standard breach must state a concrete trigger scenario and failure mode — skip style taste and vague worries. Distinguish hard violations/bugs from judgement calls, and let documented repo standards override baseline smells. Skip anything tooling already enforces. Stay concise (~450 words for small diffs), but never drop concrete bugs or security/data-loss findings to fit a word cap."

**Spec subagent prompt** *(when a spec source exists)* must include:

- The exact diff command, the untracked-file list (if present), and the commit list (if applicable).
- The path or contents of the spec/requirements.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that was not asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding. Stay concise (~400 words for small diffs), without dropping real spec gaps."

### 5. Aggregate

Present the reports under `## Standards` and `## Spec` headings, verbatim or lightly cleaned. Do **not** merge or rerank findings across axes.

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Do not pick a single winner across axes.

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

Reporting them separately prevents one axis from masking the other.
