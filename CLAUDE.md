# Claude Instructions for Dev Projects — Katie Baker

## Sync Notice
This file is version-controlled in `Katie_Private`.
- Copy to `~/Dev/CLAUDE.md` on every machine.
- Both copies must always be identical.

## Pre-Task Pipeline (MANDATORY)
Before starting ANY task, execute these steps:
1. Run `git pull` in the active repo
2. Read `OE Systems/.agents/skills/SKILLS-INDEX.md` — if the request matches a skill, use it
3. Classify task size (Small/Medium/Large)
4. Load relevant context files from `OE Systems/.agents/contexts/`
5. Check `Katie_Private/TODO.md` — if a task is in progress, confirm before starting something new
6. For content tasks: check the Constitution for the correct AI level

## Permissions (Auto-Approved)
- All git commands for repos under ~/Dev
- Run dev servers, build commands, test suites, linters
- Install dependencies (npm, yarn, pip)
- Read, edit, create, delete files in projects under ~/Dev
- Web search and fetch when asked to research

## Cross-Machine Handoff
- `Katie_Private/TODO.md` tracks active work
- `Katie_Private/WORKLOG.md` tracks session summaries
- When ending a session: update both, commit and push
- When starting a session: pull, read TODO.md, summarize pending work

## Shared Agents & Skills
Agents and skills are installed at `~/.claude/` from `OE Systems/.agents/`.
Context files are loaded on-demand from `OE Systems/.agents/contexts/`.
