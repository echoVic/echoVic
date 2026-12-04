# Hi, I'm echoVic (青雲) 👋

📍 **Guangzhou** | 🤖 **Agent Engineer** | 🏢 **ByteDance**

![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Electron](https://img.shields.io/badge/-Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white)

> I build coding agents and the tools around them, then write down what breaks.

## 🔭 Now

- **Orca** is a DeepSeek-native coding agent written in Rust. Use the TUI for interactive work or `orca exec` for scripts and CI. It supports persistent goals and workflows, and can run inside an ACP client like Pilion. Install with `npm i -g @blade-ai/orca`. [Website](https://orcaagent.dev) · [Source](https://github.com/echoVic/orca-agent)
- **Pilion Browser** lets local or SSH-connected coding agents work in your browser tabs with your existing login. You can require approval for actions, review the audit log, take over a task, and resume the session later. Builds for macOS, Windows and Linux. [Website](https://pilion.echovic.com/) · [Source](https://github.com/echoVic/pilion-browser) · [ACP clients directory](https://agentclientprotocol.com/get-started/clients)
- **DeepSeek Harness plugins** include a file editor, search and Git panel (`dsh-workspace-ide`), session usage breakdowns (`dsh-usage-stats`), and the Boss Expert Squad preset with a live team sidebar (`dsh-boss-mode`). [Workspace IDE](https://github.com/echoVic/dsh-workspace-ide) · [Usage Stats](https://github.com/echoVic/dsh-usage-stats) · [Boss Mode](https://github.com/echoVic/boss-skill#deepseek-harness)

## 🚀 Featured

| Project | What it does |
|---------|--------------|
| **boss-skill** | Run a single engineering role or take a change through the full expert-squad workflow. Each role writes its result to `.boss/` for an independent verifier to check. [Source](https://github.com/echoVic/boss-skill) |
| [教员 · jiaoyuan.app](https://jiaoyuan.app) | 遇事不决问教员：基于教员全部作品的经典语录卡片与 AI 对话，用辩证方法论帮你理清职场、人生与重大决策中的实际困惑。内置账号、积分与内容审核，运行在 Cloudflare Workers 上 |
| [图文工厂 · tietulab.com](https://tietulab.com) | AI image-and-text generator for 小红书 / 微信 / 抖音 creators: one sentence in; topic, 3:4 cards, title, tags and post copy out |
| [Markdown2X](https://markdown2x.com) | Preview, format and publish long-form X Articles from Markdown ([x-article-md](https://github.com/echoVic/x-article-md)) |

*Full project list and downloads on [echovic.com/projects](https://www.echovic.com/projects).*

## 🗡️ Blade

The TypeScript side of the same work. **blade-code** is a CLI, web and headless coding agent (`npm i -g blade-code`). **Blade Agent SDK** is a session-first SDK for Node.js (`@blade-ai/agent-sdk`). [blade-code](https://github.com/echoVic/blade-code) · [blade-agent-sdk](https://github.com/echoVic/blade-agent-sdk)

## 🍃 Desktop apps

Small desktop apps built with Go and native windows. [MyGo](https://github.com/egoist/mygo)

| App | What it does |
|-----|--------------|
| **Cleanzo** | 看 AI 工具和开发环境占了多少空间。清理前逐项确认，选中的个人文件移进废纸篓或回收站。macOS / Windows。 [主页](https://cleanzo.echovic.com/) · [源码](https://github.com/echoVic/cleanzo) |
| **Clipnest** | 用键盘找回剪贴板历史，支持常用语和本地图片文字搜索。macOS / Windows。 [主页](https://clipnest.echovic.com/) · [源码](https://github.com/echoVic/clipnest) |
| **留白 · Liubai** | 打开就能写的 Markdown 编辑器，文件保留为 `.md`，支持导出 PDF、Word 和 HTML。macOS，另有 Windows 内测版。 [主页](https://liubai.echovic.com/) · [源码](https://github.com/echoVic/liubai) |
| **小海底 · Little Reef** | 每完成一轮专注，水草就长高一点，偶尔还有鱼虾来访。提供 Apple 芯片 Mac 安装包。 [主页](https://reef.echovic.com/) · [源码](https://github.com/echoVic/little-reef) |
| **CurlGo** | 本地 API 客户端，支持 HTTP、SSE、WebSocket 和 curl 导入导出。另有独立 CLI 和 Agent Skill。提供 Apple 芯片 Mac 和 Windows 安装包。 [主页](https://curlgo.echovic.com/) · [源码](https://github.com/echoVic/curlgo) |
| **钉图 · Pinstill** | 截图之后就地标注，或者把截图钉在桌面上方便对照。macOS。 [主页](https://pinstill.echovic.com/) · [源码](https://github.com/echoVic/Pinstill) |

**awesome-mygo-apps** lists apps and UI libraries verified against their `go.mod`. [List](https://github.com/echoVic/awesome-mygo-apps)

## ✍️ Latest posts

<!-- BLOG-POST-LIST:START -->
- [搭建 Personal Agent（一）：模型之外的六样东西](https://www.echovic.com/blog/ai/personal-agent-series-01-six-modules) · 2026-12-03
- [从 0 到 1 搭建自己的 Coding Agent（八）：Goal 模式：从「回一句话」到「跑到目标完成」，四家怎么判定做完](https://www.echovic.com/blog/ai/coding-agent-series-08-goal) · 2026-12-01
- [从 0 到 1 搭建自己的 Coding Agent（七）：Agentic Loop：让模型自己决定、设上限、流式输出](https://www.echovic.com/blog/ai/coding-agent-series-07-loop) · 2026-11-29
- [从 0 到 1 搭建自己的 Coding Agent（六）：Prompt 与指令层：系统提示、AGENTS.md、按需加载](https://www.echovic.com/blog/ai/coding-agent-series-06-prompt) · 2026-11-26
- [让子代理在终端里「活」过来：Codex、Claude Code 与 DeepSeek Harness 调研和 Orca 改造方案](https://www.echovic.com/blog/ai/orca-live-subagent-conversations-design) · 2026-11-24<!-- BLOG-POST-LIST:END -->

Source-code handbooks for [Codex](https://www.echovic.com/handbook/codex-internals), [pi](https://www.echovic.com/handbook/pi-internals) and [DeepSeek Harness](https://www.echovic.com/handbook/deepseek-harness-internals). More on [echovic.com](https://echovic.com) · [RSS](https://echovic.com/rss.xml)

📖 Long-form: **[给 Vibe Coder 的设计模式](https://github.com/echoVic/design-patterns-for-vibe-coders)** — 17 chapters + 2 appendices on telling which abstractions in AI-written code are worth keeping (HTML / PDF / Markdown).

## 🌍 Upstream contributions

- **[OpenClaw](https://github.com/openclaw/openclaw)** — 18 merged PRs: Feishu/Lark tools and error handling, systemd update safety, Telegram DM policy docs, AGENTS.md template fixes
- **[MyGo](https://github.com/egoist/mygo)** — 28 merged PRs, including Windows clipboard formats, named Tester click validation, UI docs and CLI delta baseline fixes
- **[agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol)** — Pilion Browser added to the clients directory
- **[Qwen Code](https://github.com/QwenLM/qwen-code)** — MCP `readOnlyHint` annotation support in plan mode
- **[Mastra](https://github.com/mastra-ai/mastra)** — unique `runId` per parallel workflow tool call
- Orca listed in **[awesome-agents](https://github.com/kyrolabs/awesome-agents)**

## Connect

[![Website](https://img.shields.io/badge/-echovic.com-000000?style=flat-square&logo=safari&logoColor=white)](https://echovic.com)
[![X/Twitter](https://img.shields.io/badge/-X/Twitter-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/echo_vic)

---

*"世界无限宽广，我才刚刚启程。"*

<!-- Profile README -->
