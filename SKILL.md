---
name: harness-in-practice
description: Set up and verify the Agent Harness workflow from the "Concurrency of Desire" (欲望的并发度) talk — including T3 Code (ADE), Claude Code / Codex / Hya harnesses, Obsidian context vault (my-obsidian-template + Zvec-Grep + lint/link bridge), project planning skill (agent-project-template), companion skills (Archify, Impeccable, Oil UI), and optional MCP servers. Use when a user asks an agent to read this repository or its slides and replicate or configure a similar environment.
---

# Harness in Practice Bootstrap Skill

Use this skill to help a user install and configure the environment shown in [slides/Harness-Talk-2026-Slides.pdf](slides/Harness-Talk-2026-Slides.pdf).

Read these files in this repository before running setup commands:

1. [notes/slides-map.md](notes/slides-map.md) — maps the 5 stages of the talk to concrete setup items.
2. [notes/software.md](notes/software.md) — verified links, prerequisites, install commands, and public alternatives for internal tools.
3. [notes/configuration.md](notes/configuration.md) — exact setup and verification commands.

If your runtime supports PDF reading and the user asks about a specific slide, read [slides/Harness-Talk-2026-Slides.pdf](slides/Harness-Talk-2026-Slides.pdf).

## Safety Rules

- Inspect the machine before installing anything. Never reinstall or overwrite tools that already work.
- Ask the user to confirm target directories and optional components before modifying system packages, dotfiles, or GitHub repositories.
- Never overwrite an existing Obsidian vault, `~/.claude`, or `~/.codex` file without checking first; use non-destructive symlinks inside `skills/` subdirectories.
- When creating a personal Obsidian repository from `Chivier/my-obsidian-template`, default to `--private` so the user's personal notes are never published accidentally.
- Never echo or commit API keys, OAuth tokens, or MCP credentials.

## Step-by-Step Workflow

### Step 1: Preflight Check (Read-Only)

Run a single read-only check to inspect the OS and installed tools:

- OS and package manager (`uname -s`, `brew`, `apt`, `winget`, etc.)
- Base runtimes: `git`, `python3` (need 3.10+ for plugin installer, 3.9+ for `plan.py`), `node` (need 22+ for `Zvec-Grep`), `npm`, `npx`, `rg`, `gh`
- Harnesses & ADEs: `t3` or `/Applications/T3 Code.app`, `claude`, `codex`, `hya`, `/Applications/Obsidian.app`
- Existing skill directories: `~/.claude/skills`, `~/.codex/skills`, `~/.agents/skills`

Summarize what is already present and what is missing in a short table.

### Step 2: Confirm Scope and Paths with the User

Ask one concise question block covering:

1. **Vault path**: Choose the `Notes` vault path (default `~/Documents/Notes`). Choose a private GitHub template repo or a local clone.
2. **Projects & Daily paths**: Where to store shared skills/repos (default `~/Projects`) and the `Daily` scratch workspace (default `~/Projects/Daily`).
3. **Optional modules**:
   - Install T3 Code and Obsidian desktop apps?
   - Install the 24 pinned Obsidian community plugins and local `Zvec-Grep` semantic index?
   - Install companion skills (`archify`, `impeccable`, `oil-ui`)?
   - Configure remote MCP servers (such as Linear or Notion)?

### Step 3: Install Selected Software

Follow the platform-appropriate commands in [notes/software.md](notes/software.md):

- Base CLI tools (`git`, `python3`, `node`, `ripgrep`, `gh`).
- **T3 Code** (`brew install --cask t3-code` on macOS, or `curl -fsSL https://t3.codes/install.sh | sh`) and **Obsidian** (`brew install --cask obsidian` on macOS, or official installer).
- At least one Agent Harness if none is present (`claude`, `codex`, or `hya`).

### Step 4: Configure Core Templates and Skills

Follow [notes/configuration.md](notes/configuration.md):

1. **Obsidian Vault (`Chivier/my-obsidian-template`)**:
   - Clone or create from template into the chosen `Notes` path.
   - Verify `AGENTS.md -> CLAUDE.md` symlink and run `python3 .claude/skills/scripts/lint_notes.py`.
   - If requested and Obsidian is closed, run `python3 scripts/install-plugins.py --all` (requires authenticated `gh`).
   - If requested and Node.js 22+ is available, run `bash .agents/skills/zvec/scripts/search.sh setup` and `bash .agents/skills/zvec/scripts/search.sh index`, then verify with `status --check-ready`.
2. **Project Planning Skill (`Chivier/agent-project-template`)**:
   - Clone into the chosen tools directory (e.g. `~/Projects/agent-project-template`).
   - Symlink into `~/.claude/skills/agent-project-template` and `~/.codex/skills/agent-project-template` (plus `~/.agents/skills/` if used).
3. **Default Entrypoints (`Daily` + T3 Code)**:
   - Initialize the `Daily` Git directory (`~/Projects/Daily`). This completes the four Slide 10 entrypoints (`No project`, `Notes`, `Daily`, project repos).
4. **Companion Skills & MCP (Optional)**:
   - Install selected skills (`archify`, `impeccable`, `oil-ui`).
   - Add selected MCP endpoints (`claude mcp add` / `codex mcp add`) and guide the user through OAuth login plus a read-only workspace check first.

### Step 5: Verify and Hand Back

Run concrete verification checks and report the results in a summary table:

1. `lint_notes.py` returns `0 error(s)` in the new `Notes` vault.
2. `search.sh status --check-ready` passes (if `Zvec-Grep` was enabled).
3. `obsidian_link_bridge.py url 'Homepage.md'` prints a valid loopback URL.
4. `plan.py new` / `board` / `next` works in a temporary Git repo (and delete the temporary directory afterward).
5. List the exact folders (`Notes`, `Daily`, and any active repo) for the user to open in **T3 Code** and **Obsidian**.
