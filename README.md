# harness-in-practice

「欲望的并发度：我们使用 Agent Harness 的经验」分享配套仓库。

- 幻灯片（60 页 PDF，含逐页讲稿批注）：[slides/Harness-Talk-2026-Slides.pdf](slides/Harness-Talk-2026-Slides.pdf)
- 博客页面：[blog.chivier.site/2026-12-18/2026/Harness-Talk/](https://blog.chivier.site/2026-12-18/2026/Harness-Talk/)
- 软件与链接清单：[notes/software.md](notes/software.md)
- 分步配置指南：[notes/configuration.md](notes/configuration.md)
- 幻灯片章节与配置对照：[notes/slides-map.md](notes/slides-map.md)

## 目标

你可以自己按文档逐项安装，也可以把本仓库直接交给 Claude Code、Codex 或 Hya 等 Agent。Agent 阅读幻灯片和说明后，会帮你装好 T3 Code 和 Obsidian 知识库。它也会挂好项目计划看板与常用 Skill，复现分享里的工作流。

## 直接交给 Agent 自动安装与配置

先克隆本仓库，再在你常用的编码 Agent 中粘贴下面的提示词：

```bash
git clone https://github.com/Chivier/harness-in-practice.git
cd harness-in-practice
```

```text
请阅读当前仓库的 README.md、SKILL.md、notes/ 目录以及 slides/Harness-Talk-2026-Slides.pdf。
我想在当前机器上复现这套 Agent Harness 工作环境：
1. 先只读检查我本机已安装的基础软件、Harness、T3 Code 和 Obsidian，列出缺失项；
2. 动手安装或写目录前，先向我确认知识库路径、项目目录以及要启用的可选模块（社区插件、Zvec-Grep 本地语义检索、常用 Skill、MCP）；
3. 按 notes/configuration.md 帮我完成软件安装、Chivier/my-obsidian-template 知识库初始化、Chivier/agent-project-template 软链接、Daily 默认入口和所选 Skill / MCP 的配置；
4. 每配完一项都跑对应的验收命令，最后用表格汇报验收结果和下一步打开方式。
```

你也可以把本仓库直接软链接为常驻 Skill：

```bash
ln -s "$PWD" ~/.claude/skills/harness-in-practice
# Codex 用户可链接到 ~/.codex/skills/harness-in-practice
```

## 这套环境包含哪五关？

分享把人在 Agent 工作流里花时间的地方拆成五关。每一关对应的核心配置如下：

| 环节 | 解决什么问题 | 复现的核心软件与配置 |
| --- | --- | --- |
| **01 开口** | 有需求时不知道去哪个终端开口，离开工位就断线 | 安装 [T3 Code](https://github.com/pingdotgg/t3code)（或 [Paseo](https://github.com/getpaseo/paseo)），固定 `No project`、`Notes`、`Daily` 与项目仓库四类默认入口 |
| **02 表达** | 每次都要重新解释计划格式、界面标准和修改位置 | 配置 [Chivier/agent-project-template](https://github.com/Chivier/agent-project-template)（支持 `.plan go next`），按需安装 [Impeccable](https://github.com/pbakaus/impeccable)、[Oil UI](https://github.com/oil-oil/oil-ui) 与截图工具 |
| **03 上下文** | Agent 读不到你读过的资料，笔记多了检索不到 | 安装 [Obsidian](https://obsidian.md/)，用 [Chivier/my-obsidian-template](https://github.com/Chivier/my-obsidian-template) 建库，启用共享 `CLAUDE.md` / `AGENTS.md`、`ripgrep` 与本地 `Zvec-Grep` 语义检索 |
| **04 放手** | 人在工单、代码、文档之间来回复制粘贴，合盖即停工 | 按需接入 Linear / Notion / Slack / [Evergarden Mail](https://github.com/Chivier/evergarden-mail) MCP，并在不休眠主机上常驻运行 ADE 服务端或 [Hermes Agent](https://github.com/NousResearch/hermes-agent) |
| **05 验收** | 看不清代码调用关系，长文字报告一眼扫不出遗漏 | 安装 [Archify](https://github.com/tt-a1i/archify) 生成可交互 HTML 架构与流程图，要求 Agent 用表格和正反状态对照图交付结果 |

## 给 Agent 的执行顺序与安全约束

当 Agent 根据本仓库自动配置环境时，应遵守以下顺序（完整细则见 [SKILL.md](SKILL.md)）：

1. **先查后装**：先用只读命令检查操作系统、包管理器、Git、Python 3.10+、Node.js 22+、`rg`、`gh`、已装 Harness、T3 Code 与 Obsidian，已有组件不重复安装。
2. **先问目录与范围**：向用户确认 `Notes`、`Projects` 和 `Daily` 的目录。再确认是否启用社区插件、`Zvec-Grep`、额外 Skill 与外部 MCP。
3. **保护隐私与已有配置**：用 `Chivier/my-obsidian-template` 创建个人远端仓库时必须默认设为 `--private`；不得覆盖用户已有的知识库、`~/.claude` 或 `~/.codex` 配置文件，Skill 一律通过子目录软链接挂载。
4. **逐项跑通验收**：
   - `Notes` 库内运行 `python3 .claude/skills/scripts/lint_notes.py`，确认 `0 error(s)`；
   - 若启用了 `Zvec-Grep`，运行 `bash .agents/skills/zvec/scripts/search.sh status --check-ready`；
   - 在临时 Git 仓库中验证 `plan.py new`、`plan.py board` 和 `plan.py next`，验证完毕后清理临时目录；
   - 接入外部 MCP 后，先读取一条已知记录核对工作区。写权限边界由用户决定。

## 仓库目录

```text
.
├── README.md                              # 总览、给 Agent 的提示词与执行约定
├── SKILL.md                               # 供 Agent 执行环境检查、安装、配置与验收的 Skill 定义
├── slides/
│   └── Harness-Talk-2026-Slides.pdf       # 60 页完整分享幻灯片（含讲稿批注与外部链接）
└── notes/
    ├── software.md                        # 软件、模板、Skill、MCP 清单、官方链接与内部工具替代说明
    ├── configuration.md                   # Obsidian 模板、项目计划模板、T3 Code、Skill 与 MCP 分步配置
    └── slides-map.md                      # 幻灯片章节、页码与配置项的文字索引
```

## 许可

本仓库文档与配置指南采用 [MIT License](LICENSE)。幻灯片引用的第三方作品归原作者所有。出处已在对应页面注明。
