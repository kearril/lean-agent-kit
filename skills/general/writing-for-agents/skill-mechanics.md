# Skill Mechanics

Skill-specific rules for [writing-for-agents](SKILL.md): frontmatter hygiene, invocation modes, cross-client portability, splitting by invocation, and router skills.

## Frontmatter and portability

Keep every `SKILL.md` compatible with the open Agent Skills specification across clients:

- **`name`**: match the parent folder name exactly (lowercase, hyphens only, globally unique across categories if distributed via flattened installers).
- **`description`**: single-line summary. Wrap in single quotes (`'...'`) whenever it contains colons (`: `), double quotes, or YAML-sensitive characters to prevent parser failures.
- **Tool-agnostic wording**: describe *capabilities* ("search the codebase", "run tests", "dispatch a read-only subagent", "invoke the skill") rather than hardcoding client-specific tool names, shell commands (like `grep`), or harness-only parameters.
- **No decorative noise**: omit emoji bullets or formatting gimmicks that burn tokens without steering behavior.

## Invocation choices

Skills trade **context load** against **cognitive load**:

- **Model-invoked (automatic + manual)**: omit `disable-model-invocation`. The `description` stays loaded in context as a top-level context pointer so the agent can discover and load the skill autonomously, and other skills can reference it. Users can still invoke it manually by name.
  - Write `description` as a crisp, narrow pointer naming the exact trigger branches and—when overlap risk is real—explicit non-triggers.
  - A pure-reference model-invoked skill can also serve as shared reference reachable by other skills.
- **User-invoked (manual only)**: set `disable-model-invocation: true` (note: enforcement depends on client support for this extension field). Zero autonomous context load, paid in human cognitive load because the user must remember to call it.
  - Keep `description` as a concise human-facing one-liner; strip long autonomous trigger lists.
  - Optionally add `argument-hint` when the user typically passes a target or focus string.

Choose model-invocation only when the agent genuinely needs to reach the skill on its own (or another skill must invoke it). If a workflow should only run when the human explicitly asks for it, make it user-invoked.

Shared reference needed by two user-invoked skills should not live inside only one of them if neither can be auto-discovered; either duplicate minimal essential context or place it in a plain external file both point to.

## Splitting by invocation

Split a skill into a separate model-invoked skill only when:

- It has a distinct leading concept and trigger condition that genuinely fires on its own, or
- Another skill or workflow needs to reach it independently.

Every new model-invoked skill adds permanent context load via its description, so independent reach must earn that cost.

## Router skills

If user-invoked skills grow beyond what the human comfortably remembers, add one **router skill** (user-invoked) that maps situations to the right skill names. Keep it concise: a router reduces human memory burden by pointing to the right skill, even when clients require the user to invoke manual skills directly.
