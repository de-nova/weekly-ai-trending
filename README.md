# Weekly AI Trending —— 每周 AI 趋势项目 Top 10

> **数据口径：** 本清单基于 GitHub Trending 的 **本周（weekly）** 页面于 **2026-12-25** 抓取到的项目，并筛选 AI、AI Agent、LLM、MCP 或与 AI 开发流程密切相关的条目。GitHub Trending 并没有“AI 分类的官方全站前十”接口；下面的编号为本周 Trending 页面中的出现顺序，并非全站精确排名。
>
> **视频说明：** 只有能够直接确认与项目对应的官方或热门视频才应当列入；本次抓取未逐项验证到可靠的直接视频地址，因此不附加 YouTube 链接，以避免误导。

## 本周排名快照

| 排名 | 项目 | Star 数 | 本周新增 |
| --- | --- | ---: | ---: |
| 1 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 12,548 | 9,476 |
| 2 | [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | 12,743 | 2,094 |
| 3 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 14,351 | 3,757 |
| 4 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 75,762 | 3,798 |
| 5 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 10,593 | 3,416 |
| 6 | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | 8,110 | 2,406 |
| 7 | [openai/plugins](https://github.com/openai/plugins) | 13,108 | 2,416 |
| 8 | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 43,579 | 3,183 |
| 9 | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 54,981 | 3,231 |
| 10 | [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | 16,774 | 2,115 |

---

## 项目详情

### 1. Cinetic

**项目链接：** [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

Cinetic 是一个用代码生成电影级发布短片与动效设计（motion design）的项目，由你的编码 Agent 执导。它基于 Remotion，并内置 agent-skills，可让 Claude Code 等编码助手把脚本、分镜与动画直接渲染成视频，适合产品发布、宣传片以及可编程视觉素材的批量生成。项目使用 TypeScript 编写，采用 MIT 许可证。

---

### 2. 3FS

**项目链接：** [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

3FS 是 DeepSeek 开源的高性能分布式文件系统，专为 AI 训练与推理负载中的存储挑战而设计。项目结合 RDMA、擦除编码（erasure coding）与 KVCache 相关优化，缓解大规模模型训练中的数据吞吐与存储瓶颈，适合构建自有 AI 基础设施。使用 C++ 编写，采用 MIT 许可证。

---

### 3. Anarlog

**项目链接：** [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

Anarlog 是一个开源、本地优先（local-first）的 AI 会议记事本，主打隐私保护。它无需机器人入会即可记录，数据保存在本地 SQLite，支持 BYOK（自带模型密钥），是 Granola 的原生 Rust/GPUI 替代方案。适合注重隐私的会议记录、转写与摘要场景，采用 MIT 许可证。

---

### 4. Claude Code Best Practice

**项目链接：** [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

这是一个系统整理 Claude Code 最佳实践的教程型仓库，主题覆盖从 vibe coding 到 agentic engineering 的演进，以及上下文工程、命令、Agent Skills、工作流等内容，帮助开发者把 Claude Code 用得更规范高效。采用 MIT 许可证。

---

### 5. Reverse API Engineer

**项目链接：** [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)

Reverse API Engineer 能把任意网站逆向工程为带类型的 API 客户端，并兼容 Claude Code、Codex、Cursor、OpenCode 等编码 Agent。它适合在没有公开 API 的站点上快速生成可编程接口与自动化脚本，节省手工分析请求的工作量。使用 Python 编写，采用 MIT 许可证。

---

### 6. Gemini Skills

**项目链接：** [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

Gemini Skills 是 Google 官方开源的 Gemini 技能集，涵盖 Gemini API、SDK 以及模型与 Agent 交互的最佳实践。它以可复用的技能形式提供，便于配合 Claude Code、Codex 等 Agent 技能生态使用。使用 Python 编写，采用 Apache-2.0 许可证。

---

### 7. OpenAI Plugins

**项目链接：** [openai/plugins](https://github.com/openai/plugins)

OpenAI Plugins 是 OpenAI 官方的插件仓库，提供扩展 OpenAI 生态能力的官方示例与实现，便于集成各类工具与工作流。仓库较新，具体能力与用法以官方 README 为准。使用 JavaScript 编写。

---

### 8. Vibe-Trading

**项目链接：** [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)

Vibe-Trading 是香港大学 HKUDS 团队推出的“个人交易 Agent”，基于 LLM 与多 Agent 编排实现量化交易、回测与策略研究，覆盖 MCP、数据分析与自动决策等环节。它适合对 AI + 金融方向进行实验与探索。使用 Python 编写，采用 MIT 许可证。

---

### 9. Agentic Awesome Skills

**项目链接：** [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

Agentic Awesome Skills 收录了 3,946+ 个可复用的 AI Agent 技能，适配 Claude Code、Codex、Cursor、Gemini CLI 等工具。AAS Core 额外提供本地目录发现、Agent 自主选择与计划预览能力，并支持 CLI、MCP 与插件形式。使用 Python 编写，采用 MIT 许可证。

---

### 10. HexStrike AI

**项目链接：** [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)

HexStrike AI 是一个高级 MCP 服务器，让 AI Agent（Claude、GPT、Copilot 等）自主调用 150+ 网络安全工具，用于自动化渗透测试、漏洞发现、漏洞赏金与安全研究。它把 LLM 与真实的攻防能力衔接起来，适合安全从业者与研究者。使用 Python 编写，采用 MIT 许可证。

---

### 说明

- 内容依据 2026-12-25 的 GitHub Trending 本周页面及各仓库公开描述整理；趋势榜单与仓库内容会快速变化。
- 每项均提供 20–500 字中文概述、项目 GitHub 链接、Star 数与本周新增 Star 数。
- 未经可靠逐项核验的 YouTube 链接已省略；欢迎通过 Issue 或 Pull Request 补充经验证的官方演示或热门视频。
- 上一版 README 已备份为 [README-2026-12-17.md](./README-2026-12-17.md)。

---

<div align="center">

Made with ❤️ by **de-nova** | Powered by GitHub & AI

</div>
