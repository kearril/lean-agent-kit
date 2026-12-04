# My Agent Kit

个人通用 Agent Skills 聚合仓与外部项目导航。

遵循开放的 [Agent Skills](https://agentskills.io/) 规范，本仓库仅收录轻量、自维护的常用技能；成体系或重依赖的外部工具与技能库直接通过下方导航索引，不再镜像搬运。

## 安装与使用

使用 [`skills`](https://github.com/vercel-labs/skills) CLI 跨客户端安装（支持 Claude Code、Antigravity、Codex、OpenCode、OMP 等）：

```bash
# 查看仓库内全部可用 skills
npx skills add kearril/my-agent-kit --list

# 交互式安装
npx skills add kearril/my-agent-kit

# 按名称安装单个 skill
npx skills add kearril/my-agent-kit --skill <skill-name>
```

## 内置 Skills

### Coding ([`skills/coding/`](./skills/coding/))

| Skill | 触发方式 | 说明 | 灵感来源 |
| :--- | :--- | :--- | :--- |
| [`how`](./skills/coding/how/SKILL.md) | 手动调用 | 派只读子代理探索代码库，输出架构心智模型或模块落位/分层建议 | `pstack` |
| [`grill-me`](./skills/coding/grill-me/SKILL.md) | 手动调用 | 基于决策树与前沿分轮的高压需求/方案访谈，逐题附推荐选项 | `mattpocock/skills` |
| [`architect`](./skills/coding/architect/SKILL.md) | 手动 / 自动 | 深模块设计与最小复用阶梯、双骨架推演，含浅模块深化与并行多方案对比参考 | `pstack` + `mattpocock/skills` + `ponytail` |
| [`tdd`](./skills/coding/tdd/SKILL.md) | 手动 / 自动 | 先定公共边界（Seam）再做红-绿垂直切片，含测试与 Mock 指南 | `mattpocock/skills` |
| [`debug`](./skills/coding/debug/SKILL.md) | 手动 / 自动 | 六阶段根因诊断（红灯反馈环、最小复现、可证伪假设、质疑前提与回归测试） | `mattpocock/skills` + `pstack` |
| [`code-review`](./skills/coding/code-review/SKILL.md) | 手动 / 自动 | 双轴并行子代理审查：规范 + 跨 diff 调用方与生产风险 + Fowler 坏味道 vs Spec 对齐 | `mattpocock/skills` + `ponytail` |
| [`unslop`](./skills/coding/unslop/SKILL.md) | 手动调用 | 清理代码冗余（复用优先、守住安全/校验红线）与中英文技术文案 AI 味 | `pstack` + `ponytail` |

### General ([`skills/general/`](./skills/general/))

| Skill | 触发方式 | 说明 | 灵感来源 |
| :--- | :--- | :--- | :--- |
| [`explain`](./skills/general/explain/SKILL.md) | 手动 / 自动 | 把复杂概念、公式、论文机制或系统架构讲到能辨认、推导与迁移；按需生成单文件离线 HTML 交互图解页 | `lijigang/ljg-skills` + `owainlewis/agent-skills` |
| [`handoff`](./skills/general/handoff/SKILL.md) | 手动调用 | 将当前会话状态、决策原因与下一步打包存盘（系统临时目录、自动脱敏），并附可直接粘贴的跨会话/跨端启动词 | `mattpocock/skills` + `CanyonRuss/skills` |
| [`writing-for-agents`](./skills/general/writing-for-agents/SKILL.md) | 手动 / 自动 | 编写与精简 `SKILL.md`、`AGENTS.md`、`CLAUDE.md` 的元指南，含 Context 预算、渐进式披露与跨端技能规范 | `mattpocock/skills` |

> 注：表中「手动调用」通过 frontmatter 的 `disable-model-invocation: true` 实现，具体生效情况取决于客户端对该扩展字段的支持。

## 外部项目导航

成体系、重维护或重依赖的外部技能集、CLI 与工具直接链接至原仓库：

### Skills 套件

- **[anthropics/skills](https://github.com/anthropics/skills)** — Anthropic 官方 Agent Skills 标杆仓（含 `docx`/`pdf`/`pptx`/`xlsx`、`frontend-design`、`doc-coauthoring`、`skill-creator` 等）：`npx skills add anthropics/skills`
- **[mattpocock/skills](https://github.com/mattpocock/skills)** — Matt Pocock 的完整软件工程与效率技能流（含 Spec/Tickets/Implement 流水线）：`npx skills add mattpocock/skills`
- **[obra/superpowers](https://github.com/obra/superpowers)** — 经典完整 Agent 开发方法论套件（头脑风暴、计划编写、系统化调试、Worktree 与多子代理协同）：`npx skills add obra/superpowers`
- **[pstack (cursor/plugins)](https://github.com/cursor/plugins/tree/main/pstack)** — Lauren Tan (`@poteto`) 的硬核工程技能、剧本与原则合集（社区跨端移植版参考 [PickleBoxer/pstack](https://github.com/PickleBoxer/pstack)）
- **[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)** — 极致极简主义「懒资深开发」模式、安全质量审查与仓库审计套件（支持 Claude Code / Codex 插件及跨端规则）
- **[lijigang/ljg-skills](https://github.com/lijigang/ljg-skills)** — 李继刚开源的中文深度思考、拆书、论文精读、概念解剖与知识铸卡技能集：`npx skills add lijigang/ljg-skills`

### CLI 与外部工具

- _待补充_

### MCP 服务

- _待补充_

## License

[MIT License](./LICENSE)
