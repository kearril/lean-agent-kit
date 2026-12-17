# Lean Agent Kit

个人向、专为前沿强模型设计的 Agent Skills 与配套工具聚合，遵循开放的 [Agent Skills](https://agentskills.io/) 规范，聚焦个人项目的开发流程。

## 设计前提

市面上的重型工作流、死板模板和事无巨细的规范，本质上是为弱模型准备的“笼子”——放在前沿强模型（Opus 及同等级）上，只会消耗上下文、限制模型发挥。

这套套件面向**只使用前沿强模型**的前提而设计，核心是**薄层契约**而非保姆式流程：

- **人管两头，模型管中间**：动手前把“做什么、怎样算做完”定成契约，做完后由独立审查者验收；怎么做交给模型，以长期维护者的标准自行权衡。
- **“做完”不由作者判断**：优先靠测试、类型、lint 等确定性检查，其次是全新上下文的独立审查子代理，最后是人。
- **只写差值**：不教模型本来就会的工程方法论；能做成代码结构或确定性检查的，不写成规则。
- **规则因失败而加，因失效而删**：只在真实会话暴露问题（或有明确触发场景的高风险隐患）时才沉淀，失效就删。
- **薄层搭配记忆**：套件本身保持极薄，只管开发闭环；跨会话的个人背景与长期经验，需要搭配agents长期记忆系统使用（例如 [TacitMemory](https://github.com/kearril/tacit-memory)，跨客户端，围绕人本身而设计的白盒记忆系统）。

## 工作流

```text
kit-spec ──► docs-local/specs/<topic>.md（目标 / 非目标 / 决策 / 验收标准）
  │
kit-ship ──► 开分支、记基线 → 实现 → 自检提交 → kit-review → 修复 → 交付 → 验收后合并、删 spec、沉淀长期约束
  │
kit-retro ─► 把观察到的失败与潜在风险沉淀为代码结构、检查、规则文件或记忆

kit-audit ─► 按需对全仓或指定目录做只读深度体检（逻辑、安全、负载、测试健康、可删冗余与 SIMPLIFIED 账本）
```

| Skill | 说明 |
| :--- | :--- |
| [`kit-spec`](./skills/kit-spec/SKILL.md) | 动手前澄清决策，定下目标、非目标、决策与可检查的验收标准并落盘为 spec |
| [`kit-ship`](./skills/kit-ship/SKILL.md) | 以长期维护者标准按 spec 在独立分支实现、自检、双轴审查并修复，交付验收后合并、清理并沉淀长期约束 |
| [`kit-review`](./skills/kit-review/SKILL.md) | 全新上下文的独立子代理双轴审查：验收轴实跑核对 spec，品味轴结合 spec 背景与预期负载只读审查代码质量与缺陷 |
| [`kit-audit`](./skills/kit-audit/SKILL.md) | 对全仓或指定目录做一次性只读深度质量与精简审计，覆盖逻辑、安全、负载、测试健康、可删冗余与 `SIMPLIFIED:` 账本 |
| [`kit-unslop`](./skills/kit-unslop/SKILL.md) | 通用代码品味与 diff 清理规则（涵盖动手前的结构约束、`SIMPLIFIED:` 标记约定与写完后的精简清理） |
| [`kit-retro`](./skills/kit-retro/SKILL.md) | 任务复盘与 agent 规则文件写作标准；把观察到的失败沉淀进环境、删掉失效规则，有具体场景的高风险隐患单列「潜在风险」 |

六个 skill 全部保持模型可发现（不设 `disable-model-invocation`），兼容跨客户端与云端环境的跨 skill 调用。触发策略分两档：

- **强流程四件套（严格触发）**：`kit-spec`、`kit-ship`、`kit-review`、`kit-audit` 仅在明确提及触发词（如 `spec`、`双轴审查`、`全仓审计`、skill 名称）或由上游流程接力时触发，并带负向护栏，避免普通讨论方案、日常开发或常规代码 review 误触发。
- **通用双件套（宽松自动触发）**：`kit-unslop`（编写、修改、重构或清理代码前，以及提及去冗余/AI 味/slop 时）与 `kit-retro`（复盘任务、总结踩坑，或编写/精简 `AGENTS.md`、`CLAUDE.md` 等规则文件时）按场景自动触发。

## 约定

- spec 存放在项目的 `docs-local/specs/` 下，`docs-local/` 需加入 `.gitignore`。
- 每个任务在独立分支上进行，原分支与基线记录在 spec 末尾，`kit-review` 据此确定审查范围。
- spec 在用户验收后直接删除，不搬运进 commit message：验收标准已落成测试，`--no-ff` 合并提交保持简洁；超出本任务、长期有效的约束或关键决策会在交付时列出，经用户确认后沉淀进检查、项目文档、规则文件或记忆。
- 实现过程中有明确上限的局部刻意简化可用 `SIMPLIFIED: <上限或前提>；<触发升级条件>` 注释标记：`kit-review` 在未超预期负载时不误报，`kit-audit` 集中扫描其是否已触顶或缺少升级条件。

## 安装

使用 [`skills`](https://github.com/vercel-labs/skills) CLI 跨客户端安装（支持 Claude Code、Codex、OpenCode、OMP 等）：

```bash
# 查看全部 skills
npx skills add kearril/lean-agent-kit --list

# 安装全部（skill 之间按相对路径互相引用，建议一起安装）
npx skills add kearril/lean-agent-kit
```

## 外部项目导航

成体系、重维护或重依赖的外部技能集、CLI 与 MCP 直接链接至原仓库，收录所有能给 Agent 扩充实操能力的工具：

### Skills 套件

- **[GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)** — Chrome / Edge / Firefox / MDN 联合维护的现代 Web 平台最佳实践按需检索技能（覆盖 200+ HTML/CSS/Web API 指南与兼容降级策略）：`npx modern-web-guidance@latest install`

### CLI 与外部工具

#### 通用能力 CLI（低噪音、结构化、非交互，大幅提升 Agent 读写与处理效率）

- **代码检索、分析与重构**
  - **[ripgrep (`rg`)](https://github.com/BurntSushi/ripgrep)** — 全文正则搜索事实标准，自动尊重 `.gitignore`、跳过二进制，极快且省上下文
  - **[fd](https://github.com/sharkdp/fd)** — `find` 的现代替代，默认遵循 `.gitignore`，按类型/后缀/深度定位文件
  - **[ast-grep (`sg`)](https://github.com/ast-grep/ast-grep)** — 基于 Tree-sitter 的跨语言 AST 级代码搜索与安全批量重构，不误伤注释与字符串
  - **[sd](https://github.com/chmln/sd)** — `sed` 的现代替代，直觉正则与字面量批量替换，规避 GNU/BSD `sed` 跨平台差异坑
  - **[tokei](https://github.com/XAMPPRocky/tokei)** — 毫秒级统计仓库语言分布与代码行数，快速摸底陌生项目体量
- **结构化数据与配置**
  - **[jq](https://github.com/jqlang/jq)** — JSON 查询与转换事实标准，按字段精准抽取大型 API 响应与日志，大幅减少上下文浪费
  - **[yq](https://github.com/mikefarah/yq)** — YAML / TOML / XML / JSON 通吃的 `jq`（Mike Farah Go 版），适合读写各类配置文件与 frontmatter
  - **[DuckDB](https://github.com/duckdb/duckdb)** — 零依赖单文件嵌入式 SQL 引擎，直接对本地 CSV / Parquet / JSON / SQLite 做聚合分析
- **协作、调测与命令运行**
  - **[GitHub CLI (`gh`)](https://github.com/cli/cli)** — 非交互管理 PR、Issue、Release，并可直接拉取失败的 CI 日志（`gh run view --log-failed`）
  - **[xh](https://github.com/ducaale/xh)** — 现代 HTTP CLI（Rust 版 HTTPie），比 `curl` 更直观地构造 JSON 请求、检视响应头与状态码，适合 Agent 调测接口
  - **[delta](https://github.com/dandavison/delta)** — `git diff` / `blame` 的高亮增强 pager，让 Agent 与人读改动时更直观、更省上下文
  - **[uv](https://github.com/astral-sh/uv)** — 极速 Python 包与脚本运行器，可用 `uv run --with ...` 零环境污染运行临时数据处理或绘图脚本
  - **[just](https://github.com/casey/just)** — 跨平台现代命令运行器（无历史包袱的 `Makefile` 替代），通过 `justfile` 与 `just --list` 为多语言/复杂项目提供统一的构建与验收入口
- **文档与多媒体处理**
  - **[pandoc](https://github.com/jgm/pandoc)** — 多格式文档双向转换瑞士军刀（Markdown / LaTeX / DOCX / PDF / HTML 互转）
  - **[Poppler](https://poppler.freedesktop.org/)** — 轻量 PDF 工具集（`pdftotext` 抽文本、`pdfinfo` 查元数据、`pdftoppm` 按页转图供多模态模型审阅公式与排版）
  - **[FFmpeg](https://ffmpeg.org/)** — 音视频转码、抽帧、裁剪与音轨提取基石
  - **[ImageMagick](https://imagemagick.org/)** — 批量图片缩放、裁切、拼接与格式转换
  - **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** — 在线视频、音频与字幕拉取，配合 Agent 做字幕总结与转录

#### Agent 专用 CLI（浏览器/桌面自动化与结构化文件操作，减少对重型 MCP 的依赖）

- **[agent-browser](https://github.com/vercel-labs/agent-browser)** — Vercel 出品的 Agent 浏览器自动化 CLI，通过无障碍树快照与元素 `ref` 操控网页，极省上下文
- **[agent-desktop](https://github.com/vercel-labs/agent-desktop)** — Vercel 出品的跨平台桌面 GUI 自动化 CLI（macOS AX / Windows UIA / Linux AT-SPI），通过系统原生无障碍树操作桌面应用
- **[OfficeCLI](https://github.com/iOfficeAI/OfficeCLI)** — 专为 AI Agent 设计的单二进制 Office 工具，免装 Office 即可精准读写、编辑与校对 `.docx` / `.xlsx` / `.pptx`

### MCP 服务

- **[Context7](https://github.com/upstash/context7)** — 按库名与具体版本精准拉取最新官方文档与代码示例的 MCP，适合需要版本精确 API 时按需查询，减少网页搜索噪音与新版本 API 幻觉

## License

[MIT License](./LICENSE)
