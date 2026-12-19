# 幻灯片结构与配置对照索引

本页对应 [slides/Harness-Talk-2026-Slides.pdf](../slides/Harness-Talk-2026-Slides.pdf)（共 60 页：正文 49 页，备用 11 页）。若当前环境无法直接解析 PDF，可按本页定位各节的工具与配置说明。

## 五关总览

| 章节 | 页码 | 要降低的人的成本 | 关键工具与做法 | 对应配置文档 |
| --- | --- | --- | --- | --- |
| 开场 | 1–4 | Agent 执行很快，人找入口、给上下文和验收很慢 | 四层架构：人 → ADE → Harness → 模型 | [software.md §2–§3](software.md) |
| **01 开口** | 5–15 | 有需求时不知道去哪个终端窗口开口 | T3 Code / Paseo、手机端续聊、跨模型切换与分叉、四个默认入口、旁聊（side chat） | [configuration.md §4](configuration.md) |
| **02 表达** | 16–28 | 反复解释改哪里、怎样算对、没过怎么办 | 写提示词三问、实体指代与好坏标准、跨组件隐式链接、CleanShot X 框选标注、`agent-project-template` 与高频 Skill 命名 | [configuration.md §2–§3](configuration.md) |
| **03 上下文** | 29–35 | Agent 读不到人读过的材料与既有判断 | Obsidian + `my-obsidian-template` 图书馆六道手续、`rg` + `Zvec-Grep` 本地检索、区分流动的会话与稳定的事实 | [configuration.md §1](configuration.md) |
| **04 放手** | 36–41 | 人在工单、代码、文档和聊天软件之间当搬运工 | Linear / Notion / Slack / 邮件 MCP、先只读校验权限边界、不休眠的常驻主机与网关 | [configuration.md §4.3、§5](configuration.md) |
| **05 验收** | 42–46 | 看不见执行过程，读不完长文本结果 | 会话状态与权限边界、用表格核对细节、用 Archify 交互图和并排状态图检查关系与冲突 | [configuration.md §3.1、§5.2](configuration.md) |
| 收尾 | 47–49 | 回顾整条链路与制作时间线 | 三条结论：善用 ADE；配好上下文与 MCP；保持行动力 | [README.md](../README.md) |
| 备用页 | 50–60 | 补充工具清单、实验边界与验收细节 | 第 51 页工具总表、第 54 页 `next` 依赖选取验收、第 55 页在 Notes 库开会话与 Obsidian 链接桥 | [software.md](software.md) · [configuration.md](configuration.md) |

## 适合直接复现的四项核心配置

1. **ADE 与四个默认开口入口**（第 3、7–15 页）：安装 T3 Code，连接本机 Claude Code / Codex / Hya，固定 `No project`、`Notes`、`Daily` 与具体项目仓库四类入口。
2. **Obsidian 上下文库**（第 29–32、55 页）：基于 [Chivier/my-obsidian-template](https://github.com/Chivier/my-obsidian-template) 建库并运行 `lint_notes.py`。按需启用 24 个固定版本插件、`Zvec-Grep` 与本地链接桥。
3. **项目计划与看板 Skill**（第 10、26、27、54 页）：克隆 [Chivier/agent-project-template](https://github.com/Chivier/agent-project-template) 并软链接到 `~/.claude/skills/` 与 `~/.codex/skills/`。在业务仓库使用 `.plan/`、`.dev/`、`.lint/`。
4. **可视化与外部工具扩展**（第 26、38–45 页）：按需安装 `archify`、`impeccable` 与 `oil-ui`。为常用工作区接入 Linear 或 Notion MCP，并配置常驻主机。
