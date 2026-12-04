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
| [`architect`](./skills/coding/architect/SKILL.md) | 手动调用 | 深模块设计、5 级复用阶梯、依赖分层与双骨架推演，含并行多方案对比参考 | `pstack` + `mattpocock/skills` + `ponytail` |
| [`tdd`](./skills/coding/tdd/SKILL.md) | 手动调用 | 先定公共边界（Seam）再做红-绿垂直切片，含系统边界 Mock/Port 约束 | `mattpocock/skills` |
| [`ship`](./skills/coding/ship/SKILL.md) | 手动调用 | 方案拍板后一键端到端编排器：按阶段加载 `architect`（按需）→ `tdd`（按需红绿）→ `unslop` → 主会话并行派规范 / Spec 只读子代理执行 `code-review` 至全绿 | 自研编排器 |
| [`debug`](./skills/coding/debug/SKILL.md) | 手动 / 自动 | 五阶段根因诊断（红灯复现环、可证伪假设、自动化探针、质疑前提与回归测试） | `mattpocock/skills` + `pstack` |
| [`code-review`](./skills/coding/code-review/SKILL.md) | 手动调用 | 双轴审查：规范 + 跨 diff 调用方与生产风险 vs Spec 对齐（支持小 diff 直审与并行盲审） | `mattpocock/skills` + `ponytail` |
| [`unslop`](./skills/coding/unslop/SKILL.md) | 手动调用 | 清理代码冗余（复用优先、守住安全/校验红线）与中英文技术文案 AI 味 | `pstack` + `ponytail` |

### General ([`skills/general/`](./skills/general/))

| Skill | 触发方式 | 说明 | 灵感来源 |
| :--- | :--- | :--- | :--- |
| [`explain`](./skills/general/explain/SKILL.md) | 手动调用 | 把复杂概念、公式、论文机制或权衡讲透；按需生成单文件离线 HTML 交互图解页 | `lijigang/ljg-skills` + `owainlewis/agent-skills` |
| [`handoff`](./skills/general/handoff/SKILL.md) | 手动调用 | 核验实时状态后将当前会话决策与下一步打包存盘（系统临时目录、自动脱敏），并附跨端启动词 | `mattpocock/skills` + `CanyonRuss/skills` |
| [`writing-for-agents`](./skills/general/writing-for-agents/SKILL.md) | 手动 / 自动 | 编写与精简 `SKILL.md`、`AGENTS.md`、`CLAUDE.md` 的元指南，含防过度约束、渐进式披露与跨端规范 | `mattpocock/skills` |

> 注：表中「手动调用」通过 frontmatter 的 `disable-model-invocation: true` 实现，具体生效情况取决于客户端对该扩展字段的支持。

## 外部项目导航

成体系、重维护或重依赖的外部技能集、CLI 与工具直接链接至原仓库：

### Skills 套件

- **[GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)** — Chrome / Edge / Firefox / MDN 联合维护的现代 Web 平台最佳实践按需检索技能（覆盖 200+ HTML/CSS/Web API 指南与兼容降级策略）：`npx modern-web-guidance@latest install`
- **[anthropics/skills](https://github.com/anthropics/skills)** — Anthropic 官方 Agent Skills 标杆仓（含 `docx`/`pdf`/`pptx`/`xlsx`、`frontend-design`、`doc-coauthoring`、`skill-creator` 等）：`npx skills add anthropics/skills`
- **[mattpocock/skills](https://github.com/mattpocock/skills)** — Matt Pocock 的完整软件工程与效率技能流（含 Spec/Tickets/Implement 流水线）：`npx skills add mattpocock/skills`
- **[obra/superpowers](https://github.com/obra/superpowers)** — 经典完整 Agent 开发方法论套件（头脑风暴、计划编写、系统化调试、Worktree 与多子代理协同）：`npx skills add obra/superpowers`
- **[pstack (cursor/plugins)](https://github.com/cursor/plugins/tree/main/pstack)** — Lauren Tan (`@poteto`) 的硬核工程技能、剧本与原则合集（社区跨端移植版参考 [PickleBoxer/pstack](https://github.com/PickleBoxer/pstack)）
- **[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)** — 极致极简主义「懒资深开发」模式、安全质量审查与仓库审计套件（支持 Claude Code / Codex 插件及跨端规则）
- **[lijigang/ljg-skills](https://github.com/lijigang/ljg-skills)** — 李继刚开源的中文深度思考、拆书、论文精读、概念解剖与知识铸卡技能集：`npx skills add lijigang/ljg-skills`

### CLI 与外部工具

#### 通用基石 CLI（低噪音、结构化、非交互，大幅提升 Agent 读写与处理效率）

- **代码检索与重构**
  - **[ripgrep (`rg`)](https://github.com/BurntSushi/ripgrep)** — 全文正则搜索事实标准，自动尊重 `.gitignore`、跳过二进制，极快且省上下文
  - **[fd](https://github.com/sharkdp/fd)** — `find` 的现代替代，默认遵循 `.gitignore`，按类型/后缀/深度定位文件
  - **[ast-grep (`sg`)](https://github.com/ast-grep/ast-grep)** — 基于 Tree-sitter 的跨语言 AST 级代码搜索与安全批量重构，不误伤注释与字符串
- **结构化数据与配置**
  - **[jq](https://github.com/jqlang/jq)** — JSON 查询与转换事实标准，按字段精准抽取大型 API 响应与日志，大幅减少上下文浪费
  - **[yq](https://github.com/mikefarah/yq)** — YAML / TOML / XML / JSON 通吃的 `jq`（Mike Farah Go 版），适合读写各类配置文件与 frontmatter
  - **[DuckDB](https://github.com/duckdb/duckdb)** — 零依赖单文件嵌入式 SQL 引擎，直接对本地 CSV / Parquet / JSON / SQLite 做聚合分析
- **协作与临时脚本运行**
  - **[GitHub CLI (`gh`)](https://github.com/cli/cli)** — 非交互管理 PR、Issue、Release，并可直接拉取失败的 CI 日志（`gh run view --log-failed`）
  - **[uv](https://github.com/astral-sh/uv)** — 极速 Python 包与脚本运行器，可用 `uv run --with ...` 零环境污染运行临时数据处理或绘图脚本
- **文档与多媒体处理**
  - **[pandoc](https://github.com/jgm/pandoc)** — 多格式文档双向转换瑞士军刀（Markdown / LaTeX / DOCX / PDF / HTML 互转）
  - **[Poppler](https://poppler.freedesktop.org/)** — 轻量 PDF 工具集（`pdftotext` 抽文本、`pdfinfo` 查元数据、`pdftoppm` 按页转图供多模态模型审阅公式与排版）
  - **[FFmpeg](https://ffmpeg.org/)** — 音视频转码、抽帧、裁剪与音轨提取基石
  - **[ImageMagick](https://imagemagick.org/)** — 批量图片缩放、裁切、拼接与格式转换
  - **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** — 在线视频、音频与字幕拉取，配合 Agent 做字幕总结与转录

#### Agent 专用 CLI（以无障碍树 `ref` 与结构化输出替代重型 MCP）

- **[agent-browser](https://github.com/vercel-labs/agent-browser)** — Vercel 出品的 Agent 浏览器自动化 CLI，通过无障碍树快照与元素 `ref` 操控网页，极省上下文
- **[agent-desktop](https://github.com/vercel-labs/agent-desktop)** — Vercel 出品的跨平台桌面 GUI 自动化 CLI（macOS AX / Windows UIA / Linux AT-SPI），通过系统原生无障碍树操作桌面应用
- **[OfficeCLI](https://github.com/iOfficeAI/OfficeCLI)** — 专为 AI Agent 设计的单二进制 Office 工具，免装 Office 即可精准读写、编辑与校对 `.docx` / `.xlsx` / `.pptx`

### MCP 服务

- _待补充_

## License

[MIT License](./LICENSE)
