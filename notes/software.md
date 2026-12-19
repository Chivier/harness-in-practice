# 软件清单与安装链接

本页整理分享幻灯片 [Harness-Talk-2026-Slides.pdf](../slides/Harness-Talk-2026-Slides.pdf) 中提到的软件、模板、Skill 和外部服务。

两个术语先在此说明：

- **Harness**：调用本地工具并把结果交回模型的运行程序，如 Claude Code、Codex、Hya。
- **ADE**（Agentic Development Environment）：统一管理多个项目与多个 Harness 会话的工作台，如 T3 Code、Paseo。

## 1. 基础运行环境

后续模板、插件安装脚本与本地语义检索依赖以下基础软件。

| 软件 | 用途 | 官方链接 | 常见安装命令（macOS 示例） |
| --- | --- | --- | --- |
| Git | 版本控制与工作树管理 | [git-scm.com](https://git-scm.com/) | `brew install git` |
| Python 3.10+ | 运行计划看板、Obsidian 插件安装与笔记检查脚本 | [python.org](https://www.python.org/) | `brew install python` |
| Node.js 22+ | 运行本地语义检索 `Zvec-Grep` 与前端技能安装器 | [nodejs.org](https://nodejs.org/) | `brew install node` |
| ripgrep (`rg`) | 笔记库文件名与原文精确检索（第 32、55 页） | [BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep) | `brew install ripgrep` |
| GitHub CLI (`gh`) | 创建模板仓库、下载并校验 Obsidian 插件发布包 | [cli.github.com](https://cli.github.com/) | `brew install gh && gh auth login` |

Linux 环境请改用系统包管理器（如 `apt`、`dnf`、`pacman`）或官方安装脚本。

## 2. ADE 工作台（01 开口）

对应幻灯片第 3、7–15、51、53 页。建议优先安装 **T3 Code**。

| 软件 | 作用 | 官方链接 | 安装命令或获取方式 |
| --- | --- | --- | --- |
| **T3 Code** | 桌面、网页与手机共用的 ADE，支持跨模型切换、分叉（fork）与旁聊（side chat） | [t3.codes](https://t3.codes/) · [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | macOS：`brew install --cask t3-code`<br>CLI：`curl -fsSL https://t3.codes/install.sh \| sh`<br>移动端：[iOS App Store](https://apps.apple.com/us/app/t3-code-remote-claude-more/id6787819824) · [Google Play](https://play.google.com/store/apps/details?id=com.t3tools.t3code) |
| **Paseo** | 另一款开源 ADE，桌面与手机连接同一后台服务，支持语音输入 | [paseo.sh](https://paseo.sh/) · [getpaseo/paseo](https://github.com/getpaseo/paseo) | 从 [GitHub Releases](https://github.com/getpaseo/paseo/releases) 或官网下载桌面端与手机端 |

## 3. Agent Harness（执行层）

对应幻灯片第 3 页。至少安装并登录其中一款，T3 Code 会自动识别本机已登录的 Harness。

| 软件 | 作用 | 官方链接 | 安装命令 |
| --- | --- | --- | --- |
| **Claude Code** | Anthropic 官方终端 Agent Harness | [anthropics/claude-code](https://github.com/anthropics/claude-code) | `curl -fsSL https://claude.ai/install.sh \| bash` 或 `npm install -g @anthropic-ai/claude-code` |
| **Codex CLI** | OpenAI 开源终端 Agent Harness | [openai/codex](https://github.com/openai/codex) | `npm install -g @openai/codex` 或 `brew install --cask codex` |
| **Hya** | Rust 编写的开源事件溯源多 Agent Harness | [hyagent.ai](https://hyagent.ai/) · [chrono-foundry/hya](https://github.com/chrono-foundry/hya) | `curl -fsSL https://get.hyagent.ai/install.sh \| sh` |
| **Pi** | 轻量开源 TypeScript Agent Harness | [earendil-works/pi](https://github.com/earendil-works/pi) | 参见仓库说明按 npm 安装 |

## 4. 表达、项目模板与常用 Skill（02 表达 & 05 验收）

对应幻灯片第 10、25–27、45、51、54 页。

| 工具或 Skill | 作用 | 官方链接 | 安装或获取方式 |
| --- | --- | --- | --- |
| **agent-project-template** | 在项目外维护编号计划 `.plan/`、草稿 `.dev/` 与检查 `.lint/`，支持 `.plan go next` | [Chivier/agent-project-template](https://github.com/Chivier/agent-project-template) | `git clone` 后软链接到 `~/.claude/skills/` 与 `~/.codex/skills/`，详见 [configuration.md](configuration.md) |
| **Archify** | 从需求或代码库生成可交互的单文件 HTML 架构图、流程图与时间线（第 45 页） | [archify.si](https://archify.si/) · [tt-a1i/archify](https://github.com/tt-a1i/archify) | `npx skills add tt-a1i/archify --skill archify`（或让 Agent 读取其 `llms.txt`） |
| **Impeccable** | 前端界面设计、UX 评审（`critique`）、质量审计（`audit`）与精修 Skill（第 26 页） | [impeccable.style](https://impeccable.style/docs) · [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 在项目或主目录执行 `npx impeccable install` |
| **Oil UI** | UI 设计与三方向离线对比 Skill（第 26 页） | [ui.oiloil.org](https://ui.oiloil.org/en/) · [oil-oil/oil-ui](https://github.com/oil-oil/oil-ui) | `npx skills add oil-oil/oil-ui --skill oil-ui` |
| **CC Switch**（可选） | 在 Claude Code、Codex 等多个 Harness 间统一同步 Skill 与配置 | [ccswitch.io](https://ccswitch.io/) · [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 从 [GitHub Releases](https://github.com/farion1231/cc-switch/releases) 下载桌面端 |
| **CleanShot X** | macOS 截图与框选标注工具（第 25 页） | [cleanshot.com](https://cleanshot.com/) | `brew install --cask cleanshot`（付费；免费或跨平台可改用 [Shottr](https://shottr.cc/) 或 [Flameshot](https://flameshot.org/)） |

## 5. 上下文浏览器与知识库（03 上下文）

对应幻灯片第 29–32、51、55 页。

| 软件或模板 | 作用 | 官方链接 | 安装或获取方式 |
| --- | --- | --- | --- |
| **Obsidian** | 本地 Markdown 双链知识库与上下文浏览器 | [obsidian.md](https://obsidian.md/) | macOS：`brew install --cask obsidian`；其他平台从官网下载 |
| **my-obsidian-template** | 按图书馆六道手续组织的 Obsidian 模板库，内置共享 `CLAUDE.md` / `AGENTS.md`、笔记检查脚本、24 个固定版本插件清单与本地语义检索封装 | [Chivier/my-obsidian-template](https://github.com/Chivier/my-obsidian-template) | 用 GitHub `Use this template` 或 `gh repo create --template` 创建个人库，详见 [configuration.md](configuration.md) |
| **Zvec-Grep** / **Zvec** | 跑在本机 CPU 上的嵌入式向量与混合检索工具（第 32、55 页） | [zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep) · [alibaba/zvec](https://github.com/alibaba/zvec) | 由 `my-obsidian-template` 内的 `.agents/skills/zvec/scripts/search.sh setup` 自动按锁文件安装 |
| **Zotero**（可选） | 学术文献管理，配合模板库导入批注 | [zotero.org](https://www.zotero.org/) | `brew install --cask zotero` |
| **Pandoc**（可选） | 文档格式导出 | [pandoc.org](https://pandoc.org/) | `brew install pandoc` |

## 6. MCP 连接与常驻运行（04 放手）

**MCP**（Model Context Protocol）是连接 AI 应用与外部系统的标准协议。对应幻灯片第 26、38–41、51 页。

| 服务或软件 | 作用 | 官方链接 | 接入方式 |
| --- | --- | --- | --- |
| **MCP 协议文档** | MCP 规范与客户端配置说明 | [modelcontextprotocol.io](https://modelcontextprotocol.io/) | 参考各 Harness 的 `mcp add` 命令 |
| **Linear MCP** | 读写工单与项目状态（第 38–40 页） | [linear.app/docs/mcp](https://linear.app/docs/mcp) | 远程流式 HTTP 端点 `https://mcp.linear.app/mcp` |
| **Notion MCP** | 读写团队文档（第 38–40 页） | [developers.notion.com/docs/mcp](https://developers.notion.com/docs/mcp) · [makenotion/notion-mcp-server](https://github.com/makenotion/notion-mcp-server) | 远程端点 `https://mcp.notion.com/mcp` 或自建本地服务 |
| **Slack MCP** | 读取频道上下文与发送进度通知（第 38、40 页） | [docs.slack.dev](https://docs.slack.dev/) | 按团队工作区权限接入官方或自托管 MCP 服务 |
| **Evergarden Mail**（可选） | 自托管邮件工作台与 MCP 服务：Agent 可读信和起草，发送必须人工批准（第 26 页） | [Chivier/evergarden-mail](https://github.com/Chivier/evergarden-mail) | 按仓库说明自托管后接入 HTTP MCP |
| **Hermes Agent**（可选） | 可部署在常驻主机上的开源个人 Agent 与消息网关，支持定时任务与聊天触发（第 41、51 页） | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | `curl -fsSL https://hermes-agent.nousresearch.com/install.sh \| bash` |
| **ntfy**（可选） | 轻量推送通知与跨设备传消息（第 26 页） | [ntfy.sh](https://ntfy.sh/) · [binwiederhier/ntfy](https://github.com/binwiederhier/ntfy) | `brew install ntfy` 或使用自托管服务端 |

## 7. 幻灯片中内部工具的公开替代对照

幻灯片提到了几项讲者团队自用的私有服务。不安装它们也能跑通整套工作流：

| 幻灯片中的名称 | 页码 | 原用途 | 公开复现时的替代方案 |
| --- | --- | --- | --- |
| **ContextBase** | 26、33、43 | 团队共享知识库，支持在文档内嵌入可交互 HTML 图 | 个人使用 `my-obsidian-template`；交互图使用 **Archify** 导出独立 `.html` 文件保存或分享 |
| **Daily Session**（`session.chivier.site`） | 43–45、50 | 跨机器只读采集各 Harness 会话记录并生成项目日报 | 单机直接在 **T3 Code** 按项目查看历史会话；在仓库内用 `agent-project-template` 的 `plan.py board` 查看进度，或参考本地可观测工具 [Chivier/IntentTrace](https://github.com/Chivier/IntentTrace) |
| **agent-manager** | 27、43、51 | 向多台开发机同步共享配置与按键设置 | 单机用软链接或 **CC Switch** 统一管理 `~/.claude/skills` 与 `~/.codex/skills`；多机可用 Git 点文件仓库（dotfiles）同步 |
| **REM / lattice skill / gpt-image** | 26、33 | 讲者在 GPU 内核实验与私有网关生图时自建的内部专项 Skill | 演示「给高频动作起固定名字」的做法（第 26–28 页）；复现时替换为你自己领域的项目 Skill |
