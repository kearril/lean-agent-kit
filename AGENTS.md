# AGENTS.md

本仓库的 skill 放在 `skills/<name>/SKILL.md`。写作标准见 [kit-retro](./skills/kit-retro/SKILL.md) 第 3 节，下面只记本仓库的格式约定。

## skill 的格式

- `name` 与目录名一致，统一以 `kit-` 为前缀；`description` 一行写清用途，含 ASCII 冒号或引号时用引号包住。
- 不加 `disable-model-invocation: true`，保持模型可发现，便于自然语言触发、跨 skill 引用并兼容对禁用项有硬限制的云端环境。通过 `description` 区分两类触发时机：强流程 skill 收紧为仅在用户明确要求或上游流程接力时使用，避免擅自介入；通用约束类 skill 按场景自动触发。
- 引用其他 skill 时，用相对路径直接读它的 `SKILL.md`，例如 `../kit-review/SKILL.md`。
- 用描述能力的说法（"派出只读子代理"），不写某个客户端特有的工具名。
