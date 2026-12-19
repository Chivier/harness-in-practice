# 软件配置指南

本页给出各组件的具体配置步骤。你可以按顺序手动执行，也可以交给 Agent 执行。Agent 应先检查本机环境，向你确认目录后再动手。

## 目录约定建议

开始前先定好四个本地路径（可按个人习惯修改，下文以此为例）：

| 变量示例 | 默认建议路径 | 用途 |
| --- | --- | --- |
| `PROJECTS_DIR` | `~/Projects`（或 `~/Documents/Projects`） | 存放代码仓库与外部模板 |
| `NOTES_DIR` | `~/Documents/Notes` | Obsidian 知识库（来自 `my-obsidian-template`） |
| `DAILY_DIR` | `~/Projects/Daily` | 日常杂项任务的默认工作目录（第 10 页） |
| `TOOLS_DIR` | `~/Projects` | 克隆 `agent-project-template` 等常驻 Skill 仓库的位置 |

---

## 1. 配置 Obsidian 知识库（`my-obsidian-template`）

对应幻灯片第 29–32、55 页。人与多个 Agent 共用同一份本地 Markdown 和同一份馆规（`CLAUDE.md` 与软链接 `AGENTS.md`）。

### 1.1 创建并克隆个人知识库

如果你已登录 `gh`，推荐用模板创建自己的**私有**仓库，避免笔记公开：

```bash
gh auth status
gh repo create Notes --private --template Chivier/my-obsidian-template --clone "$HOME/Documents/Notes"
```

如果暂不建远端仓库，也可以直接克隆模板并移除原远端：

```bash
git clone https://github.com/Chivier/my-obsidian-template.git "$HOME/Documents/Notes"
git -C "$HOME/Documents/Notes" remote remove origin
```

### 1.2 校验共享规则与笔记结构

进入知识库根目录，确认 `AGENTS.md` 软链接与笔记检查脚本正常：

```bash
cd "$HOME/Documents/Notes"
ls -l AGENTS.md CLAUDE.md
python3 .claude/skills/scripts/lint_notes.py
```

预期输出包含 `0 error(s)`。

### 1.3 安装 24 个固定版本的社区插件（可选）

模板库保留了 24 个插件的启用清单与 19 份初始配置。第三方插件代码不提交进 Git。安装前请**先关闭 Obsidian**，且确保已登录 `gh`：

```bash
cd "$HOME/Documents/Notes"
python3 scripts/install-plugins.py --all
```

脚本会从官方 GitHub Releases 下载指定版本，并按 `scripts/plugins.json` 逐个校验 SHA-256。只用核心双链功能时可跳过此步。

安装完成后打开 Obsidian，选择「打开本地仓库」并指向 `$HOME/Documents/Notes`。首次启用社区插件前，请先审查列表再点击信任。

### 1.4 初始化本地语义检索 `Zvec-Grep`（可选，推荐）

对应幻灯片第 32、55 页。需要 Node.js 22+、`npm` 和 `ripgrep`。首次运行 `index` 会下载多语言本地 CPU 嵌入模型 `local/potion-multilingual-128m`。

```bash
cd "$HOME/Documents/Notes"
search=.agents/skills/zvec/scripts/search.sh
bash "$search" setup
bash "$search" index
bash "$search" status --check-ready
bash "$search" query '如何查找图书馆藏书' --limit 5 --preview short
```

索引保存在 `.zvec-grep/`，默认已被 `.gitignore` 与 `.stignore` 排除。每台机器各自建库，不要跨机同步该目录。

### 1.5 验证本地 Obsidian 链接桥（可选）

对应幻灯片第 55 页。链接桥只监听 `127.0.0.1:27124`，让终端或 ADE 里的回复能一键跳回 Obsidian 对应笔记：

```bash
cd "$HOME/Documents/Notes"
python3 .claude/skills/scripts/obsidian_link_bridge.py url 'Homepage.md'
python3 .claude/skills/scripts/obsidian_link_bridge.py status
```

需要常驻开启时，可在独立终端运行 `python3 .claude/skills/scripts/obsidian_link_bridge.py serve`。

---

## 2. 配置项目计划模板（`agent-project-template`）

对应幻灯片第 10、26、27、54 页。该模板作为外部 Skill 安装，不向目标仓库复制脚本或 `AGENTS.md`。它只在目标仓库创建被 Git 忽略的 `.plan/`、`.dev/`、`.lint/`。

### 2.1 克隆并软链接到各 Harness 的 Skill 目录

```bash
mkdir -p "$HOME/Projects" "$HOME/.claude/skills" "$HOME/.codex/skills"
git clone https://github.com/Chivier/agent-project-template.git "$HOME/Projects/agent-project-template"

ln -sfn "$HOME/Projects/agent-project-template" "$HOME/.claude/skills/agent-project-template"
ln -sfn "$HOME/Projects/agent-project-template" "$HOME/.codex/skills/agent-project-template"
```

如果你还使用读取 `~/.agents/skills/` 的工具，可同样补一条软链接：

```bash
mkdir -p "$HOME/.agents/skills"
ln -sfn "$HOME/Projects/agent-project-template" "$HOME/.agents/skills/agent-project-template"
```

### 2.2 在任意项目中初始化并验收 `.plan go next`

对应幻灯片第 27、54 页的依赖选取验收法。下面用一个临时目录测试 `plan.py`：

```bash
demo_dir="$(mktemp -d)"
(
  cd "$demo_dir"
  git init -b main
  python3 "$HOME/Projects/agent-project-template/scripts/plan.py" new '验证计划看板与依赖选取'
  python3 "$HOME/Projects/agent-project-template/scripts/plan.py" board
)
rm -rf "$demo_dir"
```

进入实际项目仓库后，常用三条命令如下：

```bash
cd /path/to/your-project
python3 ~/.claude/skills/agent-project-template/scripts/plan.py new '交付一个可验证的里程碑'
python3 ~/.claude/skills/agent-project-template/scripts/plan.py board
python3 ~/.claude/skills/agent-project-template/scripts/plan.py next
```

配置好软链接后，可直接对 Agent 说「`.plan go next`」。Agent 会按依赖顺序挑出第一项可执行的任务。

---

## 3. 配置表达与可视化验收 Skill

对应幻灯片第 26、45 页。按需安装以下三项高频开源 Skill：

### 3.1 Archify（交互式结构图与验收图）

```bash
npx skills add tt-a1i/archify --skill archify -g -a claude-code
npx skills add tt-a1i/archify --skill archify -g -a codex
```

使用示例：对 Agent 说「用 Archify 画出当前仓库的数据流图」。

### 3.2 Impeccable（前端界面评审与精修）

在需要做前端界面的项目根目录运行：

```bash
npx impeccable install
```

重载会话后可运行 `/impeccable init`（Codex 中输入 `$impeccable init`）、`/impeccable critique` 或 `/impeccable audit`。

### 3.3 Oil UI（UI 设计与多方案并排对比）

```bash
npx skills add oil-oil/oil-ui --skill oil-ui -g -a claude-code
npx skills add oil-oil/oil-ui --skill oil-ui -g -a codex
```

使用示例：对 Agent 说「用 `oil-ui` 生成三个布局不同的离线对比方案」。

---

## 4. 配置 T3 Code 与四个默认开口入口

对应幻灯片第 7–15 页。解决「有了需求，不知道去哪个窗口开始对话」。

### 4.1 准备日常目录并加入 T3 Code

先创建日常小事用的 `Daily` 目录：

```bash
mkdir -p "$HOME/Projects/Daily"
git -C "$HOME/Projects/Daily" init -b main
```

启动 T3 Code（桌面应用或在终端运行 `t3`），确认已识别本机登录的 Claude Code、Codex 或 Hya。把以下入口固定为日常习惯（第 10 页）：

| 当你遇到什么需求 | 在 T3 Code 里去哪里开口 |
| --- | --- |
| 只有一个念头，还没想好归属 | 直接在 **No project** 开草稿会话 |
| 读到文章、论文或想查旧记录 | 打开 **Notes** 项目（指向 `$HOME/Documents/Notes`） |
| 写一次性脚本、查系统问题等日常小事 | 打开 **Daily** 项目（指向 `$HOME/Projects/Daily`） |
| 值得单独建仓库推进的功能或工具 | 打开对应项目仓库，用 `agent-project-template` 拆计划 |

### 4.2 熟练使用三个会话动作（第 9、11–15 页）

1. **中途换模型**：同一会话里让一个模型写初稿，再切另一个模型挑漏洞。
2. **分叉（fork）**：从某条回复分出新分支试第二种方案，保留原主线。
3. **旁聊（side chat）**：主会话执行任务时，在旁边单独追问局部问题。定好结论后，再回主会话发一句明确指令。

### 4.3 手机端与常驻主机（第 8、41 页）

想在合上笔记本或出门后用手机继续对话：

1. 留一台不休眠的主机运行 T3 Code 服务端。macOS 可关闭自动休眠，或短时运行 `caffeinate -dimsu`。
2. 在手机上安装 T3 Code App，通过局域网、[Tailscale](https://tailscale.com/) 或官方远程连接配对到该主机。
3. 如需夜间定时任务或聊天触发，可在该主机部署 [Hermes Agent](https://github.com/NousResearch/hermes-agent)。

---

## 5. 按需接入 MCP（04 放手）

对应幻灯片第 38–40 页。把工单、文档和通知接进会话，减少人在几个窗口之间来回复制粘贴。

### 5.1 接入 Linear 与 Notion 远程 MCP

以 Claude Code 和 Codex CLI 为例：

```bash
# Claude Code
claude mcp add --transport http linear https://mcp.linear.app/mcp
claude mcp add --transport http notion https://mcp.notion.com/mcp

# Codex CLI
codex mcp add linear --url https://mcp.linear.app/mcp
codex mcp add notion --url https://mcp.notion.com/mcp
```

首次连接时按终端或客户端提示完成浏览器 OAuth 授权。

### 5.2 先只读核对，再放开写操作（第 38、43 页）

每接入一个外部 MCP，先按下面三步验收，不要直接放开批量写入：

1. **核对工作区**：先让 Agent 读取一条你认识的工单或文档，确认连对了团队空间。
2. **核对写权限边界**：区分「新建草稿或改状态」与「对外发送或合并代码」。对外发送前，要求 Agent 停下等你确认。[Evergarden Mail](https://github.com/Chivier/evergarden-mail) 默认只起草，发送需人工批准。
3. **成对验收边缘情况**（第 40 页）：要求 Agent 交回「有失败项」和「全部通过」两份结果。这样能避免把空白页误判成通过。
