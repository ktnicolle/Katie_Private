---
title: OE Agent Operating Procedures
type: reference
version: "5.0-draft"
status: Draft
last_updated: "2026-04-17"
---

<!-- SOURCE OF TRUTH — OE Systems/constitution/staging/v5/02-AGENT-OPS.md -->
<!-- Distributed copies live in each repo's agent/ folder as AGENT-OPS.md -->

# OE Agent Operating Procedures

> **Version:** 5.0-draft  
> **Status:** Draft — pending team review  
> **Read this when:** You are an AI agent performing any multi-step task, OR you are a human setting up agent workflows.

This document contains the operating procedures that AI agents follow when working in OE repositories. The [OE Constitution](01-CONSTITUTION.md) defines the principles; this document defines the procedures.

**If you are an agent reading this:** Read this entire document before starting your task. The procedures here are mandatory, not optional.

---

## Table of Contents

- [§A — Pre-Task Pipeline](#a--pre-task-pipeline)
- [§B — Save Order & Git Workflow](#b--save-order--git-workflow)
- [§C — Work Preservation](#c--work-preservation)
- [§D — TODO & Recovery](#d--todo--recovery)
- [§E — Agent Management](#e--agent-management)
- [§F — Context Conservation](#f--context-conservation)
- [§G — File Discovery](#g--file-discovery)

---

## §A — Pre-Task Pipeline

### §A.0. Slash Commands — Quick Reference

For every team member: `OE Systems/docs/onboarding/slash-commands.md` is the canonical cheatsheet for what slash commands exist, when to use them, and when to use natural language instead.

**At-a-glance for Claude:** when the user types a slash command, route to the matching skill. When the user describes a workflow that matches a skill's trigger phrase (see `.agents/skills/SKILLS-INDEX.md`), offer the skill or run it. Do not fabricate slash commands that don't exist — check SKILLS-INDEX first.

**Auto-fired skills** (do not run manually unless the auto-trigger failed): `/session-start`, usage threshold notices, `/usage-tips` emissions, the auto-sync daemon (per §H), pre-edit pull hook.

### §A.1. Pipeline steps

Run these steps in order before starting any task:

| Step | Check | Action |
|------|-------|--------|
| 0 | **Version Check** | Compare repo's `.ai-version` against `OE Systems/.ai-version`. Alert if outdated. |
| 1 | **Auto-Pull** | Run `git pull` in the active repo before making changes. Alert on conflicts. |
| 1.5 | **Recent Files** | Run `bash [PersonalRepo]/scripts/update-recent-files.sh` from Dev root to refresh RECENT-FILES.md. |
| 2 | **Skill Check** | Read `OE Systems/.agents/skills/SKILLS-INDEX.md`. If the request matches a skill trigger, use that skill. |
| 3 | **Task Classification** | Classify task size: Small / Medium / Large (see §C). |
| 4 | **Context Loading** | Load only context files relevant to this task (see progressive loading rules). |
| 4.5 | **Cross-Repo Lookup** | If the user asks about content that doesn't appear to live in the current repo, read `REPO-MAP.md` (in this repo's root, or `OE Systems/REPO-MAP.md` if absent) before saying "I don't know." Match keywords/tags to point them to the likely repo. |
| 5 | **TODO Check** | Read `TODO.md` in the active work repo (the single shared file with initiator labels), plus `[PersonalRepo]/TODO.md` for private tasks. If a task is in progress, confirm before starting something new. Default location for new TODOs is the **work repo**, not the personal repo (see §D.1). |
| 6 | **Constitution Check** | For content tasks: confirm AI level before writing (see 01-CONSTITUTION.md §1). |

Skip steps that don't apply (e.g., skip Constitution Check for pure code tasks, skip Auto-Pull if no repo is active).

---

## §B — Save Order & Git Workflow

### §B.1. Save Order: Disk → Git → Notion (Mandatory)

Always follow this order:

1. **Write to local files first.** All edits happen on disk. Files are the working copy.
2. **Commit and push to git.** Once work is complete or at a checkpoint, stage, commit, and push.
3. **Sync to Notion last** (only for repos with a Notion database). Sync in batch after all file work is complete — not after every individual edit.

**Why:** Git is the recovery mechanism. Notion is the presentation layer. A file committed to git is recoverable. A file only in Notion is not version-controlled.

#### §B.1.1. Commit Discipline — Frontend Especially

Frontend edits (`.tsx`, `.jsx`, `.ts`, `.js`, `.css`, `.html`, `.vue`, `.svelte`) are high-frequency, low-permanence work until committed. They are disproportionately vulnerable to silent loss from `git pull`, cross-machine sync, and session end.

**Hard rule: never end a session with uncommitted frontend files.** Never run `git pull` against a dirty working tree — commit first or explicitly ask the user.

Full protocol in `.agents/contexts/commit-discipline.md`. Auto-loaded for any session touching frontend work. Session-end skill enforces the clean-tree check.

**Notion sync scripts:** Repos that mirror to Notion carry a `notion-sync.js` in the repo root and a `_meta/notion-sync.yaml` config. The canonical list of Notion-synced repos is not maintained here — check each repo for the presence of `notion-sync.js`. Commands, when present:

```bash
node notion-sync.js push <file>      # Push one file to Notion
node notion-sync.js push --all       # Push all tracked files (batch)
node notion-sync.js pull <file>      # Pull from Notion to local
node notion-sync.js status           # Show sync status
```

### §B.2. Git Commit Conventions

- Imperative mood in subject line ("Add feature" not "Added feature")
- 50-character subject line maximum
- Include `Co-Authored-By: [AI name] <noreply@anthropic.com>` on AI-assisted commits
- Branch naming: `feature/description`, `bugfix/description`, `hotfix/description`
- Use `[WIP]` prefix for commits mid-task; remove it on the final commit

### §B.3. Cloud / Web Agent Branch Policy

When operating via a cloud agent that creates a separate working branch (e.g., `claude/feature-name-XXXXX`):

1. **Merge all work into the repo's default working branch** before pushing. Do not leave finished work on an agent branch.
2. The "default working branch" is repo-specific:
   - Most repos → `main` (check the repo's current default if unsure)
   - `DDrop Unity` → `develop` (never push to `master` — that is the release branch)
   - If unsure, check `git branch` or ask the user.
3. Push the default working branch to the remote.
4. Delete the agent branch after merging.

### §B.4. Frontmatter on All Database Documents

Every document in a Notion-synced repo must have YAML frontmatter. The `ai_level` field is optional — if omitted, the repo default applies.

---

## §C — Work Preservation

### §C.1. Core Principle

AI agents can be interrupted at any time — usage limits, timeouts, context exhaustion, network loss. Work that exists only in the agent's context is permanently lost. **Never hold completed work only in context. Treat every step as potentially the last.**

### §C.2. Task Classification

| Size | Description | Protocol |
|------|-------------|----------|
| **Small** | 1–3 steps, single file | Save to disk as you go. No TODO entry needed. |
| **Medium** | 4–10 steps, multiple files, 5–30 min | Write a brief plan to `[Name]_TODO.md` before starting. Update after each step. |
| **Large** | 10+ steps, multi-file, 30+ min, or heavy research | Full planning phase. Break into independently completable chunks. |

### §C.3. Incremental Save Rules

Apply to **all tasks**, not just large ones:

1. **One-unit rule:** Never accumulate more than one completed unit of work in context without writing to disk. A "unit" = a file edit, a code change, a research finding, a document section.
2. **Commit at every natural boundary:** After finishing a feature, completing a section, or reaching any coherent checkpoint. For living documents, a "natural boundary" is completing a section, answering a specific question, or reaching a state where the document is coherent without the next item.
3. **Multi-file changes:** Save each file as it's completed, not all at the end.

### §C.4. Chunked Writing (Mandatory for Long Documents)

When writing documents expected to exceed ~150 lines or requiring extensive research:

**Phase 1 — Plan first:**
1. Conduct broad initial research or identify all items to process
2. Write outline/plan to disk with section descriptions
3. Commit and push immediately with `[WIP]` prefix

**Phase 2 — Write section by section:**
1. Research and write each section to disk immediately after it's ready
2. Commit every 2–3 sections with `[WIP]` prefix and push
3. Final commit removes `[WIP]` when document is complete

### §C.5. Progress Manifest Protocol (Mandatory for Multi-Step Agent Tasks)

**When to create a manifest:**
- Any spawned agent doing multi-step work
- Any cloud or background agent task
- Any task producing 3+ files or a document exceeding ~100 lines
- Any batch processing task

**Manifest file:** Create `.progress.md` in the output directory before doing any work.

```markdown
# Progress: [Task Name]

**Status:** In Progress | Partial | Complete | Failed
**Agent:** [agent name or "inline"]
**Started:** [ISO date]
**Last updated:** [ISO date]
**Output location:** [path]

---

## Plan

[Full task description — enough for a cold-start session to understand
the goal without re-asking the user.]

## Manifest

| # | Item | Status | Notes |
|---|------|--------|-------|
| 1 | [section/file/chunk] | done | [decisions] |
| 2 | [section/file/chunk] | in-progress | |
| 3 | [section/file/chunk] | planned | |

## Recovery Notes

[Key decisions, sources checked, approaches tried/rejected,
user preferences — anything a fresh session needs to continue.]
```

**Status values:** `done` (on disk, committed), `in-progress` (partially written), `planned` (not started), `skipped` (with reason), `blocked` (needs user input).

**The write-commit-resume cycle:**
1. Plan: Create manifest with all items. Commit with `[WIP]`.
2. Loop: Mark `in-progress` → write → mark `done` → update timestamp. Commit every 1–3 items.
3. Close: Update status to `Complete`. Final commit removes `[WIP]`.

**Critical rule:** Never hold more than ONE completed item only in context.

### §C.6. Research Agent Disk-First Protocol

Research agents (web searches, document analysis, multi-source synthesis) are the highest risk for total data loss on timeout.

**Protocol:**
1. **Before research begins:** Create an output file on disk with a header and empty sections.
2. **After each source fetch:** Immediately append the source URL, key findings, and relevant quotes to the output file.
3. **Every 3–5 sources:** Write a running summary at the top of the file.
4. **Commit after every major section** (if git is available). Use `[WIP]` prefix.
5. **Final step:** Complete synthesis at the top; per-source notes as appendix. Return message = brief summary pointing to the file on disk.

**Prompt template for research agents:**
```
Write all findings to [output_path] as you go. After each source, append
its URL and key findings immediately — do not accumulate in context.
The file on disk is your primary output. Your return message should be
a brief summary pointing to the file.
```

**Scoping limits per agent:** Max 5–7 web searches; max 3–4 full page fetches. Split larger topics into multiple agents.

---

## §D — TODO & Recovery

### §D.1. TODO File Structure

Every repo uses a two-layer TODO system:

**Personal TODO:** `[repo]/[Name]_TODO.md`  
- One person's tasks, decisions, and recovery context for this repo.
- The individual owns it; others read but don't edit.
- Personal TODO index lives in each team member's personal repo (see [USER-POLICIES.md §P5](03-USER-POLICIES.md)).

**Team TODO:** `[repo]/TODO.md`  
- High-level overview of who is working on what in this repo.
- Updated by anyone, after updating their personal TODO.

```markdown
# [Repo Name] — Team TODO

## Active Work

| Person | Task | Status | Personal TODO |
|--------|------|--------|--------------|
| [Person] | [Task name] | In Progress | [Person]_TODO.md |

## Blocked

| Person | Task | Blocker |
|--------|------|---------|

## Recently Completed
- [YYYY-MM-DD] [Person] — [Task completed]
```

**Personal TODO format (medium/large tasks):**

```markdown
## Status: IN PROGRESS

## Current Task
[Brief description]

## Context
- Repo: [repo name and path]
- Branch: [branch name]
- Key files: [files being modified]
- Decisions: [any decisions made during the task]

## Steps
- [x] Step 1 — done
- [ ] Step 2 — next up

## Recovery Notes
[Anything a fresh session needs to know to continue without asking the user]
```

### §D.2. Graceful Handoff

If the conversation is getting long, many steps remain, or usage limits may be approaching:

1. Stop at the current logical checkpoint — don't start a step that can't be completed.
2. Save all in-progress work to disk — even partial work is better than lost work.
3. Update TODO with exactly what's done, what's next, and any context.
4. Commit and push everything.
5. Notify the user: *"Progress saved to TODO.md and committed. Say 'continue the TODO' to resume."*

### §D.3. Recovery Protocol

When resuming after an interruption:
1. Read TODO.md or progress files from disk.
2. Read any `[WIP]` documents to see what's already written.
3. Continue from the next incomplete step — do not redo completed work.
4. Do not re-read files already processed unless their content is needed now.

---

## §E — Agent Management

### §E.1. Subagent Delegation

**When to delegate:**
- Research tasks (web searches, document analysis) — intermediate results stay contained
- Large file reading (10+ files for analysis) — only the summary enters parent context
- Test suite runs — verbose output stays isolated
- Codebase exploration — scanning many files for patterns

**When spawning any multi-step agent, always include:**
> *"Read AGENT-OPS.md in the repo root before starting. Follow the Resilient Writing Protocol — create a .progress.md manifest, write to disk after each item, commit every 1-3 items with [WIP] prefix."*

**Scoping rules:**
- **Read-only agents** (reviewers, auditors): `tools: [Read, Grep, Glob]`
- **Research agents**: `tools: [Read, Grep, Glob, WebFetch, WebSearch]`
- **Code writers**: `tools: [Read, Write, Edit, Bash, Glob, Grep]`
- Always whitelist tools explicitly — do not leave the list empty.

**Parallelization:**
- **Parallel dispatch:** 3+ unrelated tasks with independent file domains and no shared state.
- **Sequential dispatch:** Tasks with dependencies, shared files, or unclear scope.
- **Background dispatch:** Research/analysis that doesn't block current work.

### §E.2. Subagent Isolation — What NOT to Pass

Do not pass to sub-agents:
- Full CLAUDE.md content
- Privacy protocol details (unless the sub-agent specifically handles private docs)
- Unrelated project context
- Parent session conversation history
- TODO.md or worklog state (unless the sub-agent needs to update it)

Pass only: the specific goal, relevant file paths, output location, and any constraints.

### §E.3. Model-Aware Task Routing

Sub-agents may be routed to different models to conserve tokens. **Ask the user before changing models.**

| Model | Use For |
|-------|---------|
| `haiku` | File search/grep, simple formatting, bulk renames, reading/summarizing files |
| `sonnet` | Research, documentation, code review, refactoring, test generation |
| `opus` | Complex architecture, multi-file changes, novel problem-solving, ambiguous requirements |

If the user says "don't change models," this is a session lock — stay on the current model for all sub-agents for the remainder of the session.

### §E.4. Agent Selection Guide

**Claude-backed agents** (paid tokens):

| Task Type | Agent | Isolation Level |
|-----------|-------|-----------------|
| Research (web) | `disk-first-researcher` | Full — scoped prompt, disk output |
| Scoped subtopic | `scoped-researcher` | Full — receives only its subtopic scope |
| File search/grep | `Explore` | Light — codebase access, focused query |
| Long-form writing / batch | `disk-first-writer` | Full — manifest + disk output |
| Code review | `security-reviewer` | Moderate — receives changed files only |
| Documentation | `code-documenter` | Moderate — receives target codebase path |
| Tests | `test-generator` | Moderate — receives code under test |

**Local-model agents** (free — Ollama; require `tools/ollama/` setup):

| Task Type | Agent | Default Model | Risk |
|-----------|-------|---------------|------|
| Summarize a local document (<20k tokens) | `local-summarizer` | `mistral` | MEDIUM |
| Research over provided files (no web) | `local-researcher` | `mistral` | MEDIUM |
| Classify items against a fixed label set | `local-classifier` | `mistral` | MEDIUM |
| Enrich records with per-field `source_quote` | `local-enricher` | `mistral` | MEDIUM |
| Code tasks — flagging, generation, narrow transforms | `local-coder` | `qwen2.5-coder:14b` | LOW / MEDIUM / HIGH per task_type |

See §E.5 for the decision policy.

---

### §E.5. Local-Model Routing (Mandatory Check)

> **Living document.** This section is updated continuously as we learn what local models do well, where they fail, and which shapes are worth routing. When Claude encounters a new pattern — a false-positive class, a task shape that works reliably, a hard block discovered in practice — it should propose an edit to this section, not file the lesson elsewhere. See §E.5.9 (Observations Log) at the bottom.

**Before executing any task that matches a local-eligible shape, Claude must evaluate whether to offload to a local agent.** This is the primary lever for extending weekly usage without additional subscription cost.

**Decision source of truth:** `.agents/contexts/local-model-routing.md` — the routing decision table. Load it on demand for any task that looks like summarization, classification, enrichment, first-pass drafting, or code-adjacent work.

#### Core rule

> If a mistake would reach a user, a client, or a shared system (Notion, git main, HubSpot, external API), **Claude handles it end-to-end**.
> Local models produce **drafts**. Every local output gets Claude verification before it leaves the workstation.

#### When to offer local routing

Before starting any eligible task, ask the user:

> "This looks like a good fit for the local model — [summary/classify/etc] over files you already have, and I can verify the output. Want me to run it locally (free) and review, or do it inline? [L] local + review / [I] inline with Claude"

**Default to local + announce** when usage crosses ≥ 60% weekly: "Running locally since you're at X% usage — I'll verify before finalizing."

**Skip the offer** for:
- Tasks under ~2 minutes of Claude work (delegation overhead isn't worth it)
- Tasks the user explicitly said to do inline
- Voice-sensitive writing (Level 0–2 per Constitution §1.1)
- Any task on the hard-block list below

#### Risk levels (for `local-coder` outputs)

Every `local-coder` invocation returns with a `RISK: LOW/MEDIUM/HIGH` banner. Surface it to the user when reporting results, and match review effort to risk:

- **LOW** — Read-only reporting (flag_* / explain_* / list_* / scope_analysis / sql_review). Verify flagged items are real before acting; never push to external systems unverified.
- **MEDIUM** — Additive generation (docstrings, test stubs, mock data, type annotations, boilerplate, commit messages, PR descriptions, config files). Diff-review before using. Commit tag: `[local-coder draft (MEDIUM), Claude-reviewed]`.
- **HIGH** — In-place logic change in a narrow scope (refactor, rename_local, rewrite_errors, standardize_logs, add_try_catch, diff_review, css_consolidate, data_transform). Diff carefully + run the full test suite + check caller impact + commit tag includes HIGH + tests-passed.

#### Hard-block shapes (local agents refuse — not overridable)

Even if Claude tries to route one of these to a local agent, the agent refuses:

- Authentication / authorization / sessions / tokens / passwords / OAuth / JWT
- Secrets / API keys / credentials / `.env` / key management / KMS
- Payments / billing / Stripe / money handling
- PII / health data / financial data / privacy-protocol content
- Multi-file refactors or architecture / API-surface changes
- Agentic coding (run-fix-iterate loops)
- Unity / GDD-aware work
- Security review (use `security-reviewer` on Claude)
- Database migrations, destructive SQL (DROP, TRUNCATE, ALTER)
- CI/CD, GitHub Actions, deployment, infra-as-code, build-system config (non-trivial)
- Git hooks (auto-execute)
- Anything whose output would be auto-applied without human review
- Voice-sensitive writing (Level 0–2 under Constitution §1.1)
- Client-facing deliverables (emails, proposals, external docs)

When in doubt: route to Claude.

#### Per-schema verification (mandatory before accepting local output)

| Schema | Claude's verification before accepting |
|--------|----------------------------------------|
| `summary` | Spot-check 2–3 factual claims; confirm word cap and focus |
| `research` (local-scope) | Open every `### Source N`; confirm quote/paraphrase accuracy; confirm `## Summary` addresses the topic |
| `classify` | Sample ≥ 10% of items; re-classify yourself; discard batch if error rate > 5% |
| `enrich` | Every field must have `source_quote` verbatim in the source; spot-check each extracted value |
| `draft` (prose) | Read as first draft; rewrite at target AI Level; apply brand voice if client-facing |
| `draft` (code, `local-coder`) | Diff against source; re-apply hard-block check; run tests if applicable; never auto-apply |

Append a `## Verification` section to the output file recording what was checked and the outcome. The audit trail lives with the artifact.

#### Budget-aware routing (Phase 3 — planned)

When weekly `pct_used ≥ 60%`, `background-worker` prefers local-eligible tasks from the queue. When `≥ 80%`, it drains only local-eligible tasks. Full details in `.agents/plans/local-model-research-agents.md` §Phase 3.

#### Setup reference

- Team install: `bash tools/ollama/team-setup.sh` (installs Ollama + pulls `mistral`, `llava`; `--all` also pulls `qwen2.5-coder:14b`, `llama3`, `nomic-embed-text`)
- Agents installed automatically by `/new-device-setup` to `~/.claude/agents/<name>/AGENT.md`
- Plan: `.agents/plans/local-model-research-agents.md`
- Team onboarding: `docs/onboarding/setup-local-models.md`
- Routing context (load on demand): `.agents/contexts/local-model-routing.md`

#### §E.5.9. Observations Log

**Record what we actually see when using local agents.** Append entries here when a pattern emerges — new failure mode, shape that works surprisingly well, hard-block discovered in practice, model choice that matters. One-line bullets under the right heading; link to the task or commit that surfaced it. Prune duplicates at the quarter boundary.

**Format per entry:** `YYYY-MM-DD — <one-line observation> — (commit/task ref)`

##### Known-good shapes (validated in production)
- 2026-04-20 — `summary` on internal docs (TROUBLESHOOTING.md, 1400 tok input) — mistral, 7s, validation ok, summary was accurate (no fabrications) — (commit 9534904)
- 2026-04-20 — `docstring` on small JS files (<50 lines) — qwen2.5-coder:14b, ~10s warm / 71s cold, JSDoc output was clean and idiomatic; code preserved exactly — (smoke test after commit 8806e37)

##### Known failure modes / false-positive patterns
- 2026-04-20 — `diff_review` on bash: qwen2.5-coder:14b misidentified here-docs (`<<'PYEOF'`) as process substitution. Happened twice in one review. When reviewing shell, be aware the model conflates these constructs. — (commit 713e205)
- 2026-04-20 — `diff_review` tends to surface style nitpicks even when instructed not to (e.g., "sed line numbers may shift"). Treat this as noise; don't act on style-only findings. — (commit 713e205)

##### Model selection notes
- 2026-04-20 — Cold-start penalty on qwen:14b is ~60s for first call after pull; subsequent calls ~10-30s. For first-use-in-a-while tasks, warm the model with a trivial prompt before the real call if latency matters.

##### Hard-block additions discovered in practice
- (none yet)

##### Routing threshold adjustments
- (none yet — default: offer local when eligible, auto-route when weekly usage ≥ 60%)

##### Open questions / things to measure
- Does `qwen:14b` outperform `qwen:7b` enough to justify the size on docstring-only tasks? (open; Phase 4 eval)
- Does `llama3` beat `mistral` on reasoning-heavy summaries? (open; Phase 4 eval)
- What's the per-shape error rate on `classify` across different label-set sizes? (open; Phase 4 eval)

---

## §F — Context Conservation

### §F.1. Proactive Compaction

Claude's context degrades as it fills — quality drops significantly above ~2/3 utilization (the exact threshold varies by model and may shift over time; treat it as a rule of thumb, not a hard number). Run `/compact` at logical breakpoints before reaching that point.

Include preservation instructions: `/compact Preserve: list of modified files, current task state, key decisions made`.

### §F.2. Targeted Reading

When reading files, use `offset` and `limit` parameters to read only the relevant portion. Do not read entire large files when only a specific section is needed.

Truncate command output: `git log --oneline -10` not `git log`. Verbose test output and large directory listings waste context tokens.

### §F.3. Compaction Survival

When context is compacted, Claude loses conversational history but retains CLAUDE.md, auto-memory, and the compaction summary:

1. **Write decisions to disk, not just conversation.** Key decisions must be in TODO.md or code comments before they get compacted away.
2. **CLAUDE.md survives compaction.** Instructions given only in conversation disappear; add persistent rules to CLAUDE.md to make them permanent.
3. **PreCompact hooks** (configured in settings.json) can inject critical context after compaction.

### §F.4. Notion Sync Timing

During a multi-file editing session: do NOT sync to Notion after each file. Finish all file edits, commit and push to git, then sync all changed files in one batch.

If the session may be interrupted: prioritize git push over Notion sync. Git is the recovery mechanism.

### §F.5. Usage Tracking + Calibration (MANDATORY for every team member)

The threshold monitor (`~/.claude/scripts/check-usage-thresholds.py`) is part of the team-distributed harness. Every team member's machine runs it. It fires inline notices on `UserPromptSubmit` so the user gets warned without polling.

**Threshold ladder** (fires when crossed upward, plus periodic re-fire while sitting in tier):

| Tier | % Range | Crossing fire | Re-fire cadence |
|---|---|---|---|
| Notice | 30, 50% | once per crossing | none |
| Warning | 75, 85% | once per crossing | every 10 turns at tier |
| Critical | 90, 95, 98% | once per crossing | every 5 turns at tier |

Up to four metrics tracked simultaneously (depending on which accounts are configured):
- **Personal weekly** (Pro account weekly cycle, anchored at `last_known_reset`)
- **Personal window** (Pro 5hr rolling session limit)
- **Org weekly** (Team account weekly cycle, separate `last_known_reset` for org)
- **Org window** (Team 5hr rolling session limit, derived from `org_log_path` if set)

**Calibration is mandatory.** The local count is a proxy — claude.ai is ground truth. Configs carry a `last_calibrated` ISO timestamp:
- **Stale at 3 days** → dashboard shows "Check actual usage" with the URL
- **Stale at 7 days** → dashboard shows "Calibration stale (Nd)" + URL prominently
- **Never calibrated** → dashboard shows "Calibrate usage" + URL on every fire

**The calibration URL is** <https://claude.ai/settings/usage>

**Calibration instructions for users:**
1. Open <https://claude.ai/settings/usage> in your browser. Make sure you're logged into the right account (Personal/Pro vs Org/Team).
2. Take a screenshot of the page (or copy the percentages: weekly + current-session + reset day/time).
3. Paste the screenshot into your Claude Code chat.
4. Say: *"Run /usage sync"* or paste in a message like *"calibrate to 81% weekly, resets Mon 2 PM"*.
5. Claude updates `usage-config.json` (or `usage-config-org.json` for the org account), stamps `last_calibrated` to now, and recomputes the dashboard.

**Tips system** (auto-emitted alongside threshold notices):

The threshold monitor calls `emit-usage-tip.py` on each fire to surface a tip from `OE Systems/.agents/scripts/usage-tips.json`. Tips are tiered:

- **always** — general efficiency (batch questions, compact proactively, reference files by path, delegate research)
- **warn** (≥75%) — conservation (defer large tasks, queue work, prefer local routing, avoid exploration)
- **critical** (≥90%) — survival (checkpoint now, verify at claude.ai, stop large tasks)

**Additional auto-trigger:** `detect-prompt-inefficiency.py` runs on each `UserPromptSubmit`. If the prompt matches a known inefficient pattern (short+vague, mega with no clear ask, explicit vague phrases, code mentioned without file path, re-asking for existing context, multi-question without structure), it emits one targeted tip. Rate-limited to one per 5 turns; each pattern fires once per rotation.

**Source of truth:**
- Tips database: `OE Systems/.agents/scripts/usage-tips.json` (version-controlled)
- Attribution: Anthropic's official best-practices article (<https://support.claude.com/en/articles/9797557-usage-limit-best-practices>) plus OE operational learnings (§E.5 + this section + §I.7)

**Team install:** `bash .agents/scripts/install-usage-hooks.sh` copies the four scripts (`check-usage-thresholds.py`, `emit-usage-tip.py`, `detect-prompt-inefficiency.py`, `usage-tips.json`) to `~/.claude/scripts/` and wires both hooks idempotently. Run during `/new-device-setup` automatically.

**Manual invocation:**
- `/usage` — show the dashboard now
- `/usage-tips` — print full tip catalogue
- `/usage sync` — calibrate from a fresh claude.ai screenshot
- `/usage checkpoint` — emergency commit + write recovery TODO

**What every Claude must do:**

1. **Surface the threshold notice when it fires** — don't suppress. The user opted in to this.
2. **When a `[reminder]` notice prefix appears**, the user is sitting in warn/critical tier. Encourage them to checkpoint and reduce session scope.
3. **When the dashboard shows "Calibration stale (Nd)" or "Never calibrated,"** mention it once early in the session: *"Your usage calibration is N days old — open https://claude.ai/settings/usage and paste a screenshot when convenient."* Don't repeat this every turn; once per session is enough.
4. **When the user pastes a claude.ai screenshot,** treat it as an implicit `/usage sync` request: extract percentages + reset day/time, update the config, stamp `last_calibrated`, confirm.
5. **Never silently skip a threshold fire** — the `[reminder]` re-fires are deliberate. If the user wants them off, they can edit the config.

**Adding a tip:** edit `usage-tips.json` with `id`, `tier`, `category`, `tip`, optional `detail`. Commit. Team members re-run install script to pull the update. Keep tips under ~200 chars and single-line.

---

## §G — File Discovery

### §G.1. Three-Layer System

Look for files in this order — check each layer before escalating:

**Layer 1 — Recent Files Index (cross-repo)**  
`[PersonalRepo]/RECENT-FILES.md` lists the ~30 most recently modified files across all repos. Check this first when the user references "that file" or any recently worked-on doc without specifying the repo.

**Layer 2 — Per-Repo Key Files**  
Active repos contain `FILES.md` in their root listing 10–30 key structural files. Read when entering a repo for the first time in a session.

**Layer 3 — Targeted Search**  
Standard Glob/Grep as fallback. Always check Layers 1–2 first.

### §G.2. Updating the Recent Files Index

Run `bash [PersonalRepo]/scripts/update-recent-files.sh` from the Dev root. The Pre-Task Pipeline runs this automatically at session start.

Parameters: `update-recent-files.sh [DEV_ROOT] [DAYS] [MAX_LINES]` — defaults: current dir, 14 days, 30 entries.

### §G.3. Notion Sync Script Setup

When a new repo needs Notion sync:

1. Ask which Notion database the repo should sync to.
2. Use `OE_Knowledge/notion-sync.js` as the reference implementation.
3. Customize: database ID, property schema, file path patterns, push/pull field mappings.
4. Add `NOTION-SYNC-PROCESS.md`, `.env.example`, `package.json`.
5. Update the Notion Sync table in §B.1 above.

The sync script lives in each repo root — not shared — because each repo has different database IDs and schemas.

---

## §H — Auto-Sync Daemon (MANDATORY for every team member)

> **Living section.** Updated as we learn. Every team member runs the auto-sync daemon. It removes manual `git pull`/`push` discipline and keeps Notion mirrors current without overwriting comment threads.

### §H.1. What it does

Five components run on every team member's machine:

| Component | Cadence | Job |
|---|---|---|
| Hot pull | every 5 min | `git pull --ff-only` on hot-tier repos (knowledge + personal) |
| Warm pull | every 30 min | `git pull --ff-only` on warm-tier repos (everything else not skipped) |
| File watcher | always-on | Detects file changes; auto-commits + pushes after 20s debounce |
| Notion sectional sync | every 2 hours | Updates only changed H2/H3/H4 sections in Notion; preserves comments on unchanged sections |
| Pre-edit pull hook | every Claude Edit/Write | Commits dirty tree, then pulls — never edit on stale state |

### §H.2. Tier model (default)

| Tier | Pull | Push | Repos |
|---|---|---|---|
| **Hot** | 5 min | Auto on change (20s debounce) | Knowledge repos + personal repo + OE Systems + Delvers Lore |
| **Warm** | 30 min | Auto on change (20s debounce) | All other working repos |
| **Skip** | — | — | Upstream forks (e.g., ComfyUI) |

Each team member's `[PersonalRepo]/auto-sync-config.json` controls their tiers. Defaults seeded by `/new-device-setup`.

### §H.3. What every Claude must know

When operating in a repo on a machine running auto-sync:

1. **Don't manually `git pull` at session start** unless something specific demands it. The Hot pull already ran in the last 5 min.
2. **Don't manually `git push` after every commit** unless the daemon is known to be off. Auto-push fires within 20s of any save.
3. **Read `[PersonalRepo]/sync-log.md` if you see warnings about it at session start** — failed pulls/pushes are logged there with timestamps.
4. **If you're about to make a multi-file change to a managed repo**, the pre-edit hook will commit any pending dirty work as `[pre-edit save]` before pulling. That's expected — don't try to bypass it.
5. **Conflict resolution stays human.** If the daemon logs "pull skipped — uncommitted changes" or "non-fast-forward," surface it to the user; never auto-stash on `.md` files (it produces ugly conflict markers).
6. **Notion comments matter.** When syncing to Notion, use the sectional sync (`scripts/auto-sync/notion-sectional.js`) rather than full-replace `notion-sync.js push --all` for any doc the team is actively commenting on. Full-replace wipes comment threads.

### §H.4. Check the heartbeat

`~/.claude/auto-sync-state/heartbeat` is touched once a minute by the file watcher. If it's stale (>10 min old), the watcher has died — restart it:
- macOS: `launchctl kickstart -k gui/$(id -u)/com.oe.auto-watch`
- Windows: `schtasks /Run /TN OE\AutoWatch`

`/session-start` skill should warn if the heartbeat is stale.

### §H.5. Install / uninstall

```bash
bash "OE Systems/scripts/auto-sync/install.sh"             # install
bash "OE Systems/scripts/auto-sync/install.sh" --uninstall # remove
```

Idempotent. Detects platform → installs launchd plists (macOS) or Task Scheduler tasks (Windows). The installer also seeds `[PersonalRepo]/auto-sync-config.json` from a template if missing.

`/new-device-setup` runs this automatically as part of onboarding.

### §H.6. Comment-preservation guarantees (Notion sync)

| Change | Comments survive? |
|---|---|
| Section unchanged since last sync | ✓ all comments preserved |
| Heading text unchanged, body changed | ✓ comments on the heading survive; ✗ comments on body blocks lost |
| Heading text renamed | ✗ heading + body re-created; all comments lost |
| Section added | n/a |
| Section deleted | n/a (no surviving comments to preserve) |

If you need full preservation, edit in Notion and let the next sync pull-back update git. For doc cleanup work that will lose comments anyway, force-replace with `node notion-sync.js push --all` for speed.

### §H.7. Tuning

`[PersonalRepo]/auto-sync-config.json`:
- `debounce_ms` — watcher debounce before auto-commit (default 20000)
- `notion_sync_interval_hours` — Notion sectional sync cadence (default 2)
- Move repos between `tiers.hot.repos` / `tiers.warm.repos` / `tiers.skip.repos` to change cadence

### §H.8. Kill-switch (per-user opt-out)

Auto-sync is opt-out via a flag file. Two locations are checked by every component (file watcher, pulls, pushes, pre-edit hook, Windows keepalive task, macOS launchd agent):

| Flag | Scope | Effect |
|---|---|---|
| `~/.claude/auto-sync-disabled` | This machine only | Daemon won't run on this device; other devices continue normally |
| `[PersonalRepo]/auto-sync-disabled` | All your machines | Synced via your private repo; disables on every machine that pulls it |

Either file present (any contents, including empty) disables the daemon entirely. **No native notifications, no console flashes, no git activity.** Only `sync-log.md` may still be written by manual script invocations.

**Disable on this machine only:**
```bash
touch ~/.claude/auto-sync-disabled
```

**Disable across all your machines** (cross-machine via private repo):
```bash
cd ~/Dev/<Name>_Private          # e.g. Ryan_Private, Nathen_Private
touch auto-sync-disabled
git add auto-sync-disabled && git commit -m "Disable auto-sync" && git push
```

**Re-enable:** delete the file (and on the cross-machine version, commit + push the deletion).

**Note:** scheduled tasks (`OE\AutoWatch` on Windows, `com.octoberendeavors.autowatch` on macOS) still wake up on their schedule and exit silently when they detect the flag — they don't need to be unregistered. To fully remove the schedules, run `install.sh --uninstall`.

**No native notifications** are emitted by the daemon on any platform (Win/Mac/Linux) as of 2026-05-05. All status reaches you via `sync-log.md` and Claude's session-start banner.

After editing config, restart the watcher (see §H.4).

### §H.8. One-Publisher Rule (for shared-resource scripts)

**Any auto-sync component that touches a single shared resource — a public Gist, a Notion page in a shared workspace, an external API endpoint, a file in a singleton location — must include an explicit owner gate. Otherwise it fans out to every team member's machine and fails for everyone but the owner.**

Examples of shared resources that need this gate:
- Public Gists (only the gist owner can `gh gist edit`)
- Notion pages owned by a specific user account (others get permission errors)
- External webhooks or API calls that are rate-limited or singleton

How to gate:

1. **Identify the owner.** Either by GitHub username (`gh api user --jq .login`), by hostname/machine ID, or by a config flag the owner sets explicitly.
2. **Check the gate at the top of the script**, before any side-effecting work.
3. **Exit 0 silently** if not the owner — never notify, never log to sync-log, never wake the user. Their machine is correctly *not* responsible.
4. **Document the owner** in the script's config file (e.g., `.gist-quick-start` carries `<username>/<gist-id>` so both the resource ID and the owner are visible).
5. **Test from a non-owner perspective** before merging — temporarily change the gate value or log in as a different user and confirm the script no-ops.

If a script doesn't have a gate and the auto-sync daemon picks it up, every team member sees errors at the cadence of whatever cron triggers it. That's noise + erodes trust in the daemon's signal.

**Rule of thumb:** before adding any new task to the auto-sync daemon (cron, hook, watcher trigger), ask "would this make sense to run on every team member's machine simultaneously?" If yes (e.g., `git pull`), no gate needed. If no (e.g., publishing to a shared external resource), add the gate.

### §H.9. Observations log

Add observations here as we discover them — false-positive patterns, newly-flaky repos, edge cases the daemon misses. Pattern: `YYYY-MM-DD — observation — (commit ref)`.

- 2026-04-27 — Initial Phase 1 + Phase 2 deployment on Windows. Image Generation needed remote URL switched from HTTPS → SSH for auto-push to work without credential prompts. Pattern: any repo with HTTPS remotes will fail silently in the auto-push pipeline; convert to SSH or run `gh auth setup-git`.
- 2026-04-27 — `publish-quick-start.sh` shipped without an owner gate, fanned out to every employee's daemon, fired "Quick Start gist FAILED" toasts every 5 minutes for non-owners. Fixed by adding owner check via `gh api user --jq .login` against `.gist-quick-start`'s `<username>/<gist-id>` format. Codified as §H.8 (One-Publisher Rule).

---

## §I — Long-Term Memory (per-user)

> **Strategy:** see `OE_Knowledge/Documents/OE-Plan-Agent-OS-Memory.md`.
> **Status:** Phase 1 active (manual capture/recall + index file imported into CLAUDE.md). Phases 2–6 planned in `OE Systems/.agents/plans/agent-os-memory-buildout.md`.

Long-term memory across sessions lives in each team member's personal repo at `<PersonalRepo>/memory/`. It complements (does not replace) `CLAUDE.md`:

- **`CLAUDE.md`** = standing instructions ("always do X")
- **`memory/`** = recallable facts, decisions, and episodes that may eventually become rules

### §I.1. Memory taxonomy

| Type | Where | Use for |
|---|---|---|
| Working | `TODO.md`, `RECENT-FILES.md`, conversation context | Current task state |
| Episodic | `memory/episodes.md`, `WORKLOG.md`, git log, `sync-log.md` | Time-stamped events |
| Semantic | `memory/facts.md`, `memory/decisions.md`, `memory/projects/<name>.md` | Preferences, conventions, decisions, project context |
| Procedural | `memory/playbooks/<name>.md`, `.agents/skills/`, `.agents/agents/` | How-to runbooks, repeatable workflows |

### §I.2. Capture (`/remember`)

Three paths, all writing to `<PersonalRepo>/memory/`:

1. **`/remember <fact|decision|episode|playbook|project>`** — explicit user command (Phase 1 — live)
2. **Claude Code auto-memory** — `autoMemoryEnabled: true`, `autoMemoryDirectory: <PersonalRepo>/memory/auto/` (Phase 2 — planned)
3. **Session-end distillation** — `/session-end` scans conversation, proposes candidates, user confirms (Phase 4 — planned)

### §I.3. Recall (`/recall`)

Three paths:

1. **Auto-injection** — `MEMORY.md` is imported into `CLAUDE.md` via `@memory/MEMORY.md`; loads on every session. Topic files load on demand.
2. **`/recall <query>`** — explicit search. v1 grep-based; v2 (Phase 3) embedding-based via `nomic-embed-text` over a local index.
3. **Pre-task hook (Phase 3+)** — when Claude is about to act on a project for the first time in a session, auto-inject `memory/projects/<project>.md` if it exists.

### §I.4. Decay (`/memory-review`)

No automatic TTL. Quarterly `/memory-review` walks entries older than 90 days; user picks **keep / archive / delete / promote**. Archived entries move to `memory/archive/<year>/`. Promotions move into `CLAUDE.md` or distributed governance docs (`CONSTITUTION.md`, `USER-POLICIES.md`) when a fact has stabilized into a rule.

### §I.5. What every Claude must know

1. **Read `MEMORY.md` at session start** — it's imported via `@memory/MEMORY.md` in `CLAUDE.md`.
2. **Don't overload it.** If `MEMORY.md` exceeds 200 lines or 25KB, surface that to the user and propose moving content into topic files.
3. **Promote, don't duplicate.** If a memory entry is already in `CLAUDE.md`, don't re-add it to memory. If memory and CLAUDE.md disagree, surface the conflict.
4. **Respect scope.** Memory in `<PersonalRepo>/memory/` is private. Team-shared memory (Phase 5) lives in `OE_Knowledge/Memory/` with explicit `scope:` frontmatter. Never auto-copy private memory to shared.
5. **Source citations.** When acting on a memory entry, cite the file:line so the user can audit. "Per `memory/facts.md:14`, you prefer X — should I do Y?"
6. **Never invent.** If `/recall` finds nothing, say so. Don't paraphrase or fabricate.

### §I.6. Privacy + USER-POLICIES interaction

`memory/` files inherit the privacy tier of the repo they live in. `<PersonalRepo>/memory/` is private to that team member. Never write client-confidential content (USER-POLICIES §P3) into `OE_Knowledge/Memory/` or any team-shared scope without explicit declassification.

### §I.8. Team-shared memory (Phase 5 — live)

**Location:** `OE_Knowledge/Memory/` mirrors the personal-repo `memory/` layout. Notion-synced via sectional sync every 2 hours so team members can read + comment in Notion.

**Scope frontmatter** — every file or entry declares one:

| Scope | Audience | Where |
|---|---|---|
| `personal` | Just the captor | `<PersonalRepo>/memory/` (default) |
| `team` | All OE team members | `OE_Knowledge/Memory/{facts,decisions,episodes}.md` |
| `brand: <name>` | Brand sub-scope (Wake / Pixelscopic / Gracious / Mindgrove / OE / etc.) | `OE_Knowledge/Memory/brands/<name>.md` |
| `client: <PREFIX>` | Client sub-scope | `OE_Knowledge/Memory/projects/<PREFIX>-<name>.md` |

**Promotion path:** personal → team via `/promote-memory`. Never automatic. Promotion includes:
1. Scope check (mandatory)
2. USER-POLICIES §P3 confirmation if `client` scope
3. Re-phrasing pass (first-person → team voice)
4. Original personal entry preserved as a redirect stub (audit trail)
5. Index re-runs automatically; both `<PersonalRepo>/memory.index.json` and `OE_Knowledge/memory.index.json` get updated

**Recall ordering:** personal first, team second. Surface scope on every result so the user knows the visibility level. The CLI `--team` flag includes both; default is personal-only.

**Hard refusals:**
- `/promote-memory` refuses entries containing client PII, financial/health data, credentials, or NDA-covered material — even after user override. Per USER-POLICIES §P3.
- `/recall --team` results that contain client-confidential content (rare — should never reach team scope, but defense in depth) must not be shown without an explicit "yes show me anyway" confirmation.

### §I.9. What every team member's Claude must know about team memory

1. **Search default is personal-only.** A new session opens with personal memory loaded via CLAUDE.md import. Team memory is opted-in per query via `/recall --team` or `--scope team`.
2. **Promote, don't duplicate.** If a personal entry is also in team memory, search will find both. Surface that the personal entry has been promoted (it has a redirect stub footer) and offer to deprecate the personal copy if appropriate.
3. **Brand and client sub-scopes are not free.** Adding to `brands/Wake.md` or `projects/BCB-...` should be a deliberate act, not a default. Most team-scope facts go in the top-level `facts.md`.
4. **Notion is read-many.** Other team members may comment on team memory in Notion. The sectional sync preserves comments on unchanged sections; only edited sections lose comments. Don't churn team memory files unnecessarily.

### §I.7. Observations log

Pattern: `YYYY-MM-DD — observation — (commit ref)`.

- 2026-04-30 — Phase 1 shipped. Memory directory + `/remember` + `/recall` + `/memory-review` skills + this §I rule.
- 2026-04-30 — Phase 2 shipped. Auto-memory enabled in distributed `claude-settings.json`; `install-auto-memory.sh` detects personal repo and points `autoMemoryDirectory` at `<PersonalRepo>/memory/auto/`. Personal Playbook template seeded for every new device via `/new-device-setup` Step 4.7.
- 2026-04-30 — Phase 3 shipped. Embedding-based recall via local Ollama `nomic-embed-text`. `memory-index.js` chunks by H2/H3/H4, hashes for incremental updates. `memory-search.js` does cosine similarity. `/recall` upgraded to v2 with grep fallback. Auto-sync watcher schedules a re-index 60s after any `memory/` change. Index stored at `<PersonalRepo>/memory.index.json` (gitignored, regenerable).
- 2026-04-30 — Phase 4 shipped. `/session-end` Step 6 added: scans conversation for candidate memory entries, proposes 1–5 with category+phrasing, writes accepted ones to `memory/` with session-distillation tag. Done in-session by Claude (not routed to local model) so the full conversation nuance is preserved.
- 2026-05-01 — Phase 5 shipped. `OE_Knowledge/Memory/` mirrors personal layout with `scope:` frontmatter. `/promote-memory` skill walks user through scope selection + USER-POLICIES §P3 check + re-phrasing pass; preserves a redirect stub in personal memory for audit trail. `memory-index.js` now builds two indexes (personal + team) when both dirs exist. `memory-search.js --team` searches both with scope-tagged results. §I.8 + §I.9 added covering scope rules and what every team member's Claude must know.

---

*Source of truth: `OE Systems/constitution/staging/v5/02-AGENT-OPS.md`. Version: 5.0-draft.*
