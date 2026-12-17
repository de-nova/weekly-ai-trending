# Weekly AI Trending —— 每周 AI 趋势项目 Top 10

> **数据口径：** 本清单基于 GitHub Trending 的 **本周（weekly）** 页面于 **2026-12-17** 抓取到的项目，并筛选 AI、AI Agent、LLM、MCP 或与 AI 开发流程密切相关的条目。GitHub Trending 并没有"AI 分类的官方全站前十"接口；下面的编号仅为本次筛选后的展示顺序，并非全站精确排名。
>
> **视频说明：** 只有能够直接确认与项目对应的官方或热门视频才应当列入；本次抓取未逐项验证到可靠的直接视频地址，因此不附加 YouTube 链接，以避免误导。

## 本周排名快照

| 排名 | 项目 | Star 数 | 本周新增 |
| --- | --- | ---: | ---: |
| 1 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | 41,845 | 6,499 |
| 2 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 18,210 | 7,756 |
| 3 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | 25,375 | 5,035 |
| 4 | [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) | 3,706 | 1,071 |
| 5 | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | 21,331 | 6,972 |
| 6 | [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | 95,264 | 3,507 |
| 7 | [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 9,671 | 3,813 |
| 8 | [jesdga95/basalt](https://github.com/jesdga95/basalt) | 7,779 | 2,714 |
| 9 | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 24,009 | 1,082 |
| 10 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 273,624 | 4,237 |

---

## 项目详情

### 1. Context Mode

**项目链接：** [mksglu/context-mode](https://github.com/mksglu/context-mode)

Context Mode 是一个免费、本地运行的编程 Agent 插件，已适配 Claude Code、Codex、Cursor、Gemini CLI、Copilot CLI 等 11 种 Agent。它把工具输出移出模型的上下文窗口，通过沙箱与 SQLite FTS5 搜索按需检索，号称可将上下文中的字节数减少约 99%；插件不收集遥测数据，所有使用数据保留在本机。

---

### 2. Decepticon

**项目链接：** [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

Decepticon 是一个面向红队的自主黑客 Agent（Autonomous Red Team Agent），基于 LLM 与 LangChain / LangGraph 编排渗透测试与漏洞利用测试流程。项目使用 Python 编写，README 提到团队正在将项目迁移到 Rust，并计划推出 Windows、Linux、macOS 桌面应用。

---

### 3. LangBot

**项目链接：** [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

LangBot 是一个把 AI Agent 接入聊天软件的开源平台，支持 Discord、Slack、Telegram、WhatsApp、LINE、微信、QQ、飞书、钉钉、Matrix 等渠道。它提供 Workflow、Agent、知识库、插件等能力，可对接 DeepSeek、Claude、Gemini、GLM、Ollama、Dify、n8n、Coze 等多种模型与工具，可自托管或使用在线服务。

---

### 4. MiniMax Code

**项目链接：** [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)

MiniMax Code 是 MiniMax 开源的 Agentic 编程工具链与本地运行时，提供终端 TUI、无头 CLI、TypeScript 与 Python SDK、ACP 服务器，以及多工作线协调器 Bunny（预览）。项目附带技术报告，目标是让编程 Agent 在成本与注意力约束下保持可用表现。

---

### 5. Magnitude

**项目链接：** [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

Magnitude 是一个用 Rust 编写的开源本地推理引擎，把模型分布到 GPU、内存（RAM）和 SSD 上运行，支持 Apple Silicon、NVIDIA、AMD、Intel 以及纯 CPU 环境。项目希望让普通的 Mac 和 PC 也能在本地运行较强的开源大模型。

---

### 6. World Monitor

**项目链接：** [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

World Monitor 是一个开源实时全球情报仪表盘，同时提供 REST API 与 MCP 服务器。它通过 AI 聚合新闻和 OSINT 信息源，覆盖地缘政治、冲突、航运咽喉、市场、网络与气候等图层，并在统一地图上实时展示；采用 AGPL-3.0 协议，支持自托管。

---

### 7. Locally Uncensored

**项目链接：** [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)

Locally Uncensored 是面向桌面端的本地 AI 工作室，把聊天、图像生成、视频生成和编程 Agent 集成在一个免费开源应用中。它主打开箱即用，不需要 Docker、终端或云服务，在本地模式下所有内容都运行在用户自己的机器上，支持 Windows 和 Linux。

---

### 8. Basalt

**项目链接：** [jesdga95/basalt](https://github.com/jesdga95/basalt)

Basalt 是面向 NVIDIA Blackwell（sm_120 / sm_121）优化的本地大模型推理引擎，支持 Qwen、DeepSeek、Gemma、GLM 等多个模型系列。对于显存放不下的 MoE 模型，它会把专家部分放到系统内存或更多 GPU 上，服务端兼容 OpenAI 与 Anthropic API，并提供网页 UI。

---

### 9. Khazix Skills

**项目链接：** [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)

Khazix Skills 是"数字生命卡兹克"开源的个人 AI Skills 合集，包含 agent-cast（多模型协作）、leader、storage-analyzer、aihot、neat-freak、hv-analysis、khazix-writer 等 7 个技能。每个技能遵循 Agent Skills 开放标准，可直接被 Claude Code、Codex、Cursor、Qoder 等 40 多种 Agent 加载使用。

---

### 10. Hermes Agent

**项目链接：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

Hermes Agent 是 Nous Research 推出的开源 AI Agent，主打"自我改进（self-improving）"，即随着使用不断成长。项目提供 Hermes Desktop 桌面端与完整文档，采用 MIT 许可证，支持多种模型与 Agent 生态集成。

---

### 说明

- 内容依据 2026-12-17 的 GitHub Trending 本周页面及各仓库公开描述整理；趋势榜单与仓库内容会快速变化。
- 每项均提供 20–500 字中文概述、项目 GitHub 链接、Star 数与本周新增 Star 数。
- 未经可靠逐项核验的 YouTube 链接已省略；欢迎通过 Issue 或 Pull Request 补充经验证的官方演示或热门视频。
- 上一版 README 已备份为 [README-2026-10-25.md](./README-2026-10-25.md)。

---

<div align="center">

Made with ❤️ by **de-nova** | Powered by GitHub & AI

</div>
