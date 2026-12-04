# Skill Mechanics

Skill-specific rules for [writing-for-agents](SKILL.md): frontmatter hygiene, invocation modes, portability, and splitting.

## Frontmatter and portability

Keep every `SKILL.md` compatible with the open Agent Skills specification across clients:

- **`name`**: match the parent folder name exactly (lowercase, hyphens only, globally unique across categories for flattened installers).
- **`description`**: concise single-line summary. Wrap in single quotes (`'...'`) when it contains colons (`: `), double quotes, or YAML-sensitive characters—and escape any interior apostrophe by doubling it (`''`), or use double quotes instead.
- **Portable wording**: describe capabilities ("search the codebase", "run tests", "dispatch a read-only subagent") instead of hardcoding client-specific tool names (e.g., `Read`, `Task`, `Skill tool`). Naming standard developer CLIs (e.g., `git`, `gh`) is fine when the task genuinely operates on them.
- **No decorative noise**: omit emoji bullets or formatting gimmicks that burn tokens without steering behavior.

## Invocation choices

- **Model-invoked (automatic + manual)**: omit `disable-model-invocation`. Its `description` stays in context on every turn so the agent can discover it autonomously; users can still invoke it manually.
  - Reserve this for workflows the agent genuinely must trigger on its own mid-task (e.g., stuck debugging, authoring agent files).
  - Keep `description` tight (~120–220 chars), front-loaded with distinct triggers and explicit non-triggers where overlap risk exists.
- **User-invoked (manual only)**: set `disable-model-invocation: true` *(enforcement depends on client support for this extension field)*.
  - Use this for deliberate human-chosen modes (planning interviews, deep architecture reviews, code reviews, cleanups, handoffs, delivery pipelines).
  - Write `description` as a clean human-facing one-liner; strip `"Use when..."` autonomous trigger lists. Add `argument-hint` when users commonly pass a target or focus.

Do **not** assume one skill can reliably invoke another skill across all clients—skill-to-skill invocation is client-dependent. Keep manual pipeline or orchestrator skills self-contained (or use subagents with explicit briefs) rather than chaining hidden skill calls.

## Splitting by invocation

Split a skill into a separate model-invoked skill only when it has a genuinely distinct trigger that must fire autonomously without colliding with sibling skills. Otherwise keep related branches inside one focused skill or make the extra entry user-invoked so it pays zero permanent context load.
