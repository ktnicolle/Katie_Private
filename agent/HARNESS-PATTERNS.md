---
title: Harness Patterns Reference
type: reference
version: "5.0-draft"
status: Draft
last_updated: "2026-04-17"
---

# Harness Patterns Reference

> **Version:** 5.0-draft
> **Audience:** Team members setting up an AI tool on a new machine, configuring automated behavior, or evaluating a new AI platform.

**This document is the implementation reference** for AI tool harnesses. It describes the mechanics — settings files, hooks, agent definitions. The **hard lines** that every OE harness must enforce live in [HARNESS.md](HARNESS.md), not here. Read HARNESS.md first.

---

## What Is a Harness?

A **harness** is the technical configuration layer that wraps an AI tool's behavior. Different AI tools have different harness surfaces:

| AI Tool | Harness Surface |
|---------|----------------|
| Claude Code | `~/.claude/settings.json`, hooks, `.claude/agents/`, `CLAUDE.md`, skills |
| Gemini CLI | `~/.gemini/config.yaml`, tool permissions, `GEMINI.md` |
| Cursor | `.cursor/rules`, MCP configs, per-repo rules |
| GitHub Copilot | `.github/copilot-instructions.md`, rule files |
| OpenAI Codex CLI | `codex.config.json`, tool permissions |

The **OE harness** (HARNESS.md) is tool-agnostic — hard lines that any harness must enforce. This document covers how to actually configure each tool's harness to implement those hard lines.

Most of what follows is Claude Code-specific because Claude Code is OE's primary harness target. When OE adopts another tool seriously, parallel sections for that tool will be added here — not rewrites of HARNESS.md.

---

## Claude Code Harness — Components

The Claude Code harness has four components:

1. **`settings.json`** — Permissions, environment variables, hook definitions
2. **Hooks** — Shell commands that Claude automatically runs when certain events occur
3. **Agent definitions** — Custom agent personas with defined tool sets, in `.claude/agents/`
4. **`CLAUDE.md` / `AGENTS.md`** — Document-level instructions Claude reads at session start

The OE pre-task pipeline — auto-pull, recent files update, skills check — is a harness pattern. It is implemented as hooks in `settings.json`, not as instructions the user types every session.

---

## settings.json

Located at `~/.claude/settings.json` (user-level, applies to all projects) or `.claude/settings.json` (project-level, overrides user settings for that project).

### Structure Overview

```json
{
  "permissions": {
    "allow": ["Bash(git *)", "Bash(npm *)", "Read", "Write", "Edit"],
    "deny": []
  },
  "hooks": {
    "UserPromptSubmit": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "bash /path/to/pre-task-hook.sh"
          }
        ]
      }
    ],
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "bash /path/to/session-end-hook.sh"
          }
        ]
      }
    ]
  },
  "env": {
    "MY_ENV_VAR": "value"
  }
}
```

### Permissions

The `permissions.allow` list contains patterns for tool calls Claude can make without asking the user. This is where the "auto-approved" behaviors from CLAUDE.md are technically implemented.

Common permission patterns:
```json
"Bash(git *)"              // All git commands
"Bash(npm *)"              // All npm commands  
"Bash(node *)"             // All node commands
"Read"                     // All file reads
"Write"                    // All file writes
"Edit"                     // All file edits
"WebFetch(*)"              // All web fetches
"mcp__notion*"             // All Notion MCP tools
```

**To add a permission:** Use the `/update-config` skill, or edit `settings.json` directly.

### Environment Variables

The `env` block injects environment variables into every Claude Code session:
```json
"env": {
  "NOTION_TOKEN": "secret_...",
  "DEV_ROOT": "F:/Dev"
}
```

---

## Hooks

Hooks are shell commands that Claude Code automatically runs when certain events occur. They are defined in `settings.json` under the `hooks` key.

### Hook Events

| Event | When It Fires | Use For |
|-------|--------------|---------|
| `UserPromptSubmit` | Before Claude processes each user message | Pre-task pipeline: git pull, recent files, usage logging |
| `Stop` | When Claude finishes a response and stops | Session end cleanup, auto-commit reminders |
| `PreCompact` | Before context compaction | Inject summary or state into the compaction context |
| `PostToolUse` | After any tool call | Logging, validation, side effects |
| `Notification` | When Claude sends a notification | Custom notification routing |

### The OE Pre-Task Hook

The OE pre-task pipeline runs as a `UserPromptSubmit` hook. It executes these steps automatically on every session start:

```bash
#!/bin/bash
# update-recent-files.sh — runs at session start
cd "$DEV_ROOT" || exit 0
bash [PersonalRepo]/scripts/update-recent-files.sh 2>/dev/null
# Log session start
echo "$(date -Iseconds),session_start" >> [PersonalRepo]/usage-log.csv
```

This implements Pipeline Steps 1.5 (Recent Files) and usage logging automatically — the user doesn't need to remember to run them.

### Writing a Hook

A hook is any executable shell command. It receives context as environment variables or stdin (depending on the event). Output to stdout is logged but not shown to the user unless the hook exits with a non-zero code (which surfaces as an error).

```bash
# Example: PostToolUse hook that logs all file writes
if [ "$TOOL_NAME" = "Write" ]; then
  echo "$(date -Iseconds),write,$TOOL_INPUT_PATH" >> ~/tool-log.csv
fi
```

**To add a hook:** Use the `/update-config` skill, or edit `settings.json` directly and restart Claude Code.

---

## Agent Definitions (`.claude/agents/`)

Custom agents are defined as YAML/markdown files in `.claude/agents/` (project-level) or `~/.claude/agents/` (user-level, available in all projects).

### Structure

```markdown
---
name: my-agent
description: "One-line description used by the Agent tool to select this agent"
tools:
  - Read
  - Grep
  - Glob
  - WebFetch
  - WebSearch
model: sonnet  # optional — defaults to current session model
---

# My Agent

Instructions for this agent go here. The agent reads this file at
invocation time and follows these instructions.

[System prompt content]
```

### OE Agent Library

Agents are maintained in `OE Systems/.agents/agents/` (source) and installed to `~/.claude/agents/` (active). The installed copy is what Claude Code uses; the source copy is what's version-controlled.

| Agent | File | Purpose |
|-------|------|---------|
| `disk-first-researcher` | `agents/disk-first-researcher.md` | Web research with disk-first protocol |
| `disk-first-writer` | `agents/disk-first-writer.md` | Long-form writing with progress manifests |
| `scoped-researcher` | `agents/scoped-researcher.md` | Research with minimal context injection |
| `art-director` | `agents/art-director.md` | Visual design advisor |
| `advisory-coordinator` | `agents/advisory-coordinator.md` | Routes advisory questions to specialist agents |

Full list: see `OE Systems/.agents/agents/`.

### Adding a New Agent

1. Create the agent file in `OE Systems/.agents/agents/<name>.md`
2. Install: copy to `~/.claude/agents/<name>/AGENT.md`
3. Add an entry to `OE Systems/.agents/agents/AGENTS-INDEX.md`
4. Test via the `Agent` tool: `Agent({subagent_type: "<name>", prompt: "..."})`

---

## §H1. Harness Loads the Constitution, Agent Ops, and Skills

**The agent documentation must be loaded into Claude's working context automatically at session start, not left to Claude to remember to read.** A constitution no one reads is not a constitution. A harness that silently injects the constitution into every session makes the rules actually govern behavior.

### §H1.1. What Gets Loaded When

| Load Timing | Documents | Mechanism |
|------------|-----------|-----------|
| Every session start | `CONSTITUTION.md` (in active repo root) | Auto-read by the Claude Code CLI (CLAUDE.md references it; hook confirms presence) |
| Every multi-step task | `AGENT-OPS.md` (in active repo root) | Injected via `UserPromptSubmit` hook when multi-step task is detected |
| When a skill is invoked | That skill's `SKILL.md` | Loaded by the `/skill-name` invocation |
| Every session start | `SKILLS-INDEX.md` from `OE Systems/.agents/skills/` | Referenced in CLAUDE.md; hook ensures path is current |
| When a task classifies as content | Relevant `contexts/*.md` files | Loaded on demand per the progressive-loading rule in CLAUDE.md |

### §H1.2. The Per-Repo Harness

Every OE repo's `.claude/settings.json` should include the following `UserPromptSubmit` hook:

```bash
#!/bin/bash
# .claude/hooks/pre-task.sh — ensures constitution and ops are loaded
REPO_ROOT="$(git rev-parse --show-toplevel 2>/dev/null || echo "$PWD")"

# 1. Version check — alert if constitution is stale
if [ -f "$REPO_ROOT/.ai-version" ] && [ -f "F:/Dev/OE Systems/.ai-version" ]; then
  LOCAL_VERSION=$(jq -r '.constitution' "$REPO_ROOT/.ai-version" 2>/dev/null)
  MASTER_VERSION=$(jq -r '.constitution' "F:/Dev/OE Systems/.ai-version" 2>/dev/null)
  if [ "$LOCAL_VERSION" != "$MASTER_VERSION" ]; then
    echo "WARNING: Constitution in this repo (v$LOCAL_VERSION) is stale. Master is v$MASTER_VERSION. Run /distribute-constitution." >&2
  fi
fi

# 2. Ensure required files exist
for f in CONSTITUTION.md AGENT-OPS.md; do
  if [ ! -f "$REPO_ROOT/$f" ]; then
    echo "WARNING: $f is missing from repo root. Run /distribute-constitution." >&2
  fi
done

# 3. Git pull (unless disabled)
cd "$REPO_ROOT" && git pull --quiet 2>/dev/null || true
```

This hook runs automatically before every user prompt. It does not inject content directly into Claude's context — instead, it guarantees the files are present so that CLAUDE.md references resolve correctly.

### §H1.3. The Global Harness (User-Level)

The user-level harness at `~/.claude/settings.json` additionally loads:

- The global skills index: `OE Systems/.agents/skills/SKILLS-INDEX.md`
- The global agents index: `OE Systems/.agents/agents/AGENTS-INDEX.md`
- The user's personal constitution amendments: `[PersonalRepo]/contexts/personal-amendments.md` (if present)

### §H1.4. Harness Distribution to All Repos

When the constitution is updated, the harness configuration (hook scripts, settings.json stanzas) must be distributed to all OE repos via the `/distribute-constitution` skill. The skill should:

1. Copy `CONSTITUTION.md`, `AGENT-OPS.md`, `AGENT-DOCS-INDEX.md` to each repo root
2. Copy/update `.claude/hooks/pre-task.sh` in each repo
3. Update `.ai-version` in each repo to match the master version
4. Verify `CLAUDE.md` in each repo references the current constitution paths

### §H1.5. Harness-Constitution Relationship

The harness is the enforcement mechanism for the constitution. Specifically:

| Constitution Rule | Harness Implementation |
|-------------------|----------------------|
| Always read constitution at session start (§4.2) | Hook checks the file exists; CLAUDE.md references it; CLI loads it |
| Auto-pull before work (AGENT-OPS §A Step 1) | Hook runs `git pull` on session start |
| Session logging (internal practice) | Hook appends to `usage-log.csv` |
| Version check (AGENT-OPS §A Step 0) | Hook compares `.ai-version` files and warns |
| Skill check (AGENT-OPS §A Step 2) | Hook ensures SKILLS-INDEX is reachable |

Without the harness, these rules depend on Claude reading CLAUDE.md and remembering to run them. With the harness, they run unconditionally.

---

## §H2. The OE Pipeline as a Harness Pattern

The OE pre-task pipeline (described in [AGENT-OPS.md §A](02-AGENT-OPS.md)) is designed to be implemented as a harness — not relying on Claude remembering to run steps, but automating them at the infrastructure level.

**Currently automated via hooks:**
- Usage logging (session start)
- Recent files index update

**Currently in CLAUDE.md (instruction-based, not automated):**
- Version check
- Git pull
- Skills index check
- TODO check

**Ideal future state:** Most pipeline steps run as hooks, so they happen regardless of whether Claude reads the full CLAUDE.md. The constitution and CLAUDE.md become lighter because the harness enforces the operational steps.

---

## Per-User Harness Setup

When setting up Claude Code on a new machine:

1. Clone `[PersonalRepo]` (or your personal repo)
2. Copy `[PersonalRepo]/claude-settings.json` to `~/.claude/settings.json`
3. Copy `[PersonalRepo]/CLAUDE.md` to `~/Dev/CLAUDE.md` (or the Dev root)
4. Verify agents are installed: `~/.claude/agents/` should contain OE agents
5. Verify skills are installed: `~/.claude/skills/` should contain OE skills
6. Agents/skills source is in `OE Systems/.agents/` — install by copying to `~/.claude/`

For full setup steps, see `[PersonalRepo]/SETUP.md`.

---

## Harness vs. Constitution

| Layer | Defined In | Who Reads It | Enforced By |
|-------|-----------|-------------|-------------|
| **Constitution** | `01-CONSTITUTION.md` | Claude (instructions) | Claude following the rules |
| **Agent Ops** | `02-AGENT-OPS.md` | Claude + agents (instructions) | Claude following the procedures |
| **Harness** | `settings.json` + hooks | Claude Code runtime | The Claude Code CLI itself |
| **Agent defs** | `.claude/agents/*.md` | Claude Code runtime + agent | The CLI + agent's own instructions |

Harnesses are more reliable than instructions because they run at the infrastructure level — they don't depend on Claude having read and internalized a rule. If you want behavior to happen reliably on every session, implement it as a hook. If you want Claude to follow a principle, put it in the constitution.

---

## Related Skills

- **`/update-config`** — Modify `settings.json` via guided prompts (permissions, hooks, env vars)
- **`/new-device-setup`** — Full device setup including harness configuration
- **`/new-repo`** — Scaffold a new repo including required constitution files

---

*Source of truth: `OE Systems/constitution/staging/v5/05-HARNESS-PATTERNS.md`. Version: 5.0-draft.*
