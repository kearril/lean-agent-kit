# My Agent Kit

个人项目开发用的 Agent Skills，遵循开放的 [Agent Skills](https://agentskills.io/) 规范。只覆盖个人项目的开发流程，不面向其他领域。

## 设计原则

前沿模型已经掌握通用的工程方法，缺的是它看不到的信息，以及它自己纠正不了的偏差。所以这套 skill：

- **人管两头，模型管中间**：动手前把"做什么、怎样算做完"定下来，做完后由独立的审查者验收；怎么做交给模型。
- **"做完"不由作者判断**：优先靠测试、类型、lint 等确定性检查，其次是全新上下文的审查子代理，最后是人。
- **只写差值**：不写模型本来就会的方法论；能做成检查的不写成规则。
- **规则因失败而加，因失效而删**：只有在真实会话里观察到问题才加规则，没用了就删。
- 由于只是一个薄层设计，需要搭配记忆系统使用，并且只适用于opus或者同等级的强模型。

## 工作流

```text
kit-spec ──► docs-local/specs/<topic>.md（目标 / 非目标 / 决策 / 验收标准）
  │
kit-ship ──► 开分支、记录基线 → 实现 → 自检并提交 → kit-review → 修复 → 用户验收后合并、删除 spec
  │
kit-retro ─► 把观察到的失败沉淀为代码结构、检查、kit-unslop 或 AGENTS.md
```

| Skill | 说明 |
| :--- | :--- |
| [`kit-spec`](./skills/kit-spec/SKILL.md) | 动手前定下目标、非目标、决策和可检查的验收标准；决策多且互相依赖时分轮追问 |
| [`kit-ship`](./skills/kit-ship/SKILL.md) | 按 spec 在独立分支上实现、自检、独立审查并修复，交给用户验收 |
| [`kit-review`](./skills/kit-review/SKILL.md) | 全新上下文的子代理双轴审查：验收轴逐条核对 spec，品味轴对照 kit-unslop 和项目规范 |
| [`kit-unslop`](./skills/kit-unslop/SKILL.md) | 代码品味的唯一来源：「写之前」的结构约束与「清理」规则；也可手动清理指定代码 |
| [`kit-retro`](./skills/kit-retro/SKILL.md) | 回顾任务，把失败沉淀进环境、删除失效规则；也是编写 skill 的标准 |

五个 skill 全部保持模型可发现（不设 `disable-model-invocation`），用自然语言即可触发，也兼容云端环境的跨 skill 调用。触发策略分两档：`kit-spec`、`kit-ship`、`kit-review` 为强流程，仅在用户明确要求进入 spec、跟随 spec 流程或要求双轴审查时触发；`kit-unslop`（写、改、清理代码时）和 `kit-retro`（编写规则文件或要求复盘时）按场景自动触发。

## 约定

- spec 存放在项目的 `docs-local/specs/` 下，`docs-local/` 需加入 `.gitignore`。spec 在任务交付后删除，有价值的内容已经变成测试和 commit message。
- 每个任务在独立分支上进行，基线记录在 spec 末尾，kit-review 以它确定审查范围。

## 安装

使用 [`skills`](https://github.com/vercel-labs/skills) CLI 跨客户端安装（支持 Claude Code、Codex、OpenCode、OMP 等）：

```bash
# 查看全部 skills
npx skills add kearril/my-agent-kit --list

# 安装全部（skill 之间按相对路径互相引用，建议一起安装）
npx skills add kearril/my-agent-kit
```

## 外部项目导航

成体系、重维护或重依赖的外部技能集、CLI 与工具直接链接至原仓库：

### Skills 套件

- **[GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)** — Chrome / Edge / Firefox / MDN 联合维护的现代 Web 平台最佳实践按需检索技能（覆盖 200+ HTML/CSS/Web API 指南与兼容降级策略）：`npx modern-web-guidance@latest install`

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
