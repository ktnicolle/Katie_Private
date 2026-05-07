---
title: OE Agent Skills Backlog
type: reference
version: "5.0-draft"
status: Draft
last_updated: "2026-04-17"
---

# OE Agent Skills Backlog

> **Version:** 5.0-draft  
> Skills to build, verify, or complete based on the constitution document set and team feedback.

Skills are invoked with `/skill-name` in Claude Code. They live in `~/.claude/skills/<name>/SKILL.md` (installed) and `OE Systems/.agents/skills/<name>/SKILL.md` (source). Each skill encodes a repeated procedure so it doesn't need to live in the constitution.

**Key insight from team review:** Extracting these procedures from the constitution into skills would reduce the constitution to ~500–600 lines (from the current ~1000) — a 40% reduction in what the AI must hold in context.

---

## Status Legend

| Status | Meaning |
|--------|---------|
| ✅ Exists | Skill is built and installed |
| 🟡 Partial | Skill exists but incomplete or not fully wired |
| ❌ Missing | Needs to be built |
| 🔍 Verify | May exist under a different name — confirm |

---

## Skills from Constitution v4 Appendix B

These 10 skills were flagged in the v4 draft as candidates for extraction from the constitution body.

| # | Skill | Status | What It Encodes | Notes |
|---|-------|--------|-----------------|-------|
| 1 | `/cloud-agent-push` | ❌ Missing | Cloud agent branch merge procedure, per-repo default branch table, cleanup steps | Extracts §B.3 of AGENT-OPS |
| 2 | `/notion-sync` | ✅ Exists | Sync commands, repo table, timing details | Verify it covers all sync timing rules from §B.1 |
| 3 | `/chunked-write` | ❌ Missing | Phase 1/Phase 2 chunked writing procedure | Extracts §C.4 of AGENT-OPS |
| 4 | `disk-first-researcher` agent | ✅ Exists | Research disk-first protocol, file templates, prompt templates, scoping limits | Verify §C.6 is fully implemented |
| 5 | `/create-todo` | ❌ Missing | Format templates for team TODO and personal TODO, initial setup | Extracts §D.1 of AGENT-OPS |
| 6 | `/resume` or `/continue-todo` | 🔍 Verify | Step-by-step recovery procedure — read progress files, find next step, resume | May be partially handled inline |
| 7 | `/handoff` | ❌ Missing | Graceful handoff procedure — checkpoint, save, update TODO, commit, notify user | Extracts §D.2 of AGENT-OPS |
| 8 | Subagent definition files | ✅ Exists | Scoping rules, tool whitelists, routing tables per agent type | Agent files in `.agents/agents/` |
| 9 | `/setup-notion-sync` | 🔍 Verify | Full 7-step sync script creation procedure for a new repo | May exist as part of `/new-repo` |
| 10 | `/new-repo` | ✅ Exists | Scaffolding procedure for required files (constitution, AGENTS.md, TODO, .ai-version) | Verify includes AGENT-OPS.md in scaffold |

---

## Skills from Team Comments (v4 Review)

These skills were proposed in the team's Notion comments during the v4 draft review.

| # | Skill | Status | What It Encodes | Source Comment |
|---|-------|--------|-----------------|----------------|
| 11 | `/escalate` | ❌ Missing | Explicit level escalation — user triggers AI to operate above current level for one exchange. Prevents accidental escalation from ambiguous phrasing. | §1 comment: "needs a more clear definition; without specific phrases a user may accidentally enable the AI to go above its station" |
| 12 | `/ai-estimate` | ❌ Missing | Structured AI estimation — triggers the estimate workflow, automatically appends `(AI estimate — verify)` tag, may include uncertainty range. | §1.5 comment: "AI Estimation should trigger a skill set including the estimate tag" |
| 13 | `/amend` | ❌ Missing | Structured constitution amendment — prompts for section reference, amendment type (add restriction / loosen), rationale, and formats the CLAUDE.md amendment block. | §3.10 comment: "Perhaps we need a /amend skill?" |
| 14 | `/critical-thinking` | ❌ Missing | Critical thinking safeguards as opt-in mode: pragmatic dissent, Socratic check, failure mode surfacing, competence check. Off by default; activated per session or per task. See Constitution §3.8. | §1.15 comment: "could be moved into a set of skills used for review/analysis" |
| 15 | `/research` | 🟡 Partial | Full research agent invocation with disk-first protocol, citation standards, and output to a specified path. | §1.9 comment: "This entire section should be a skill, or set of skills given to an AI Agent" |

---

## Existing Skills — Verify & Maintain

These skills are believed to exist and should be verified as complete and wired correctly.

| Skill | Installed At | Verify |
|-------|-------------|--------|
| `/commit-message` | `~/.claude/skills/commit-message/` | Generates Conventional Commits-formatted message from staged changes |
| `/pr-review` | `~/.claude/skills/pr-review/` | Systematic PR review checklist |
| `/queue` | `~/.claude/skills/queue/` | Background task queue management |
| `/new-repo` | `~/.claude/skills/new-repo/` | Verify it includes AGENT-OPS.md in the scaffold |
| `/distribute-constitution` | `~/.claude/skills/distribute-constitution/` | Verify it copies from `constitution/staging/v5/` not root |
| `/session-end` | `~/.claude/skills/session-end/` | Save state, update TODO/WORKLOG, commit, push |
| `/session-start` | `~/.claude/skills/session-start/` | Pre-task pipeline execution |
| `disk-first-researcher` | `~/.claude/agents/disk-first-researcher/` | Default research agent |
| `disk-first-writer` | `~/.claude/agents/disk-first-writer/` | Batch/long-form writing agent |

---

## Priority Build Order

Based on frequency of need and gap size:

1. **`/handoff`** — High frequency. Every multi-step session needs it. Simple to build.
2. **`/escalate`** — High frequency. Prevents accidental level violations. Simple.
3. **`/chunked-write`** — Medium frequency. Prevents the most common data loss pattern.
4. **`/create-todo`** — Medium frequency. Standardizes TODO setup.
5. **`/ai-estimate`** — Medium frequency. Prevents number invention, enforces labeling.
6. **`/amend`** — Low frequency but high value. Prevents malformed amendments.
7. **`/critical-thinking`** — Low frequency. Opt-in mode for specific use cases.
8. **`/cloud-agent-push`** — Low frequency but error-prone without a skill.

---

## Skill File Format

Each skill lives in `OE Systems/.agents/skills/<skill-name>/SKILL.md`:

```markdown
---
name: skill-name
description: One-line description for SKILLS-INDEX.md
trigger: "When the user invokes /skill-name or says '...'"
---

# /skill-name

[What this skill does, when to use it]

## Steps

[Step-by-step procedure the AI follows]

## Examples

[Example invocations]
```

After creating, add an entry to `OE Systems/.agents/skills/SKILLS-INDEX.md` and install to `~/.claude/skills/<name>/SKILL.md`.

---

*Source of truth: `OE Systems/constitution/staging/v5/04-SKILLS-TODO.md`. Version: 5.0-draft.*
