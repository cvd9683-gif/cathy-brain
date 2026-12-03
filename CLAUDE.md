# Cathy's Claude Code entry point

Read these shared files first:

@~/cathy-brain/AGENTS.md
@~/cathy-brain/AI-SLOP-RULES.md
@~/cathy-brain/about-me.md
@~/cathy-brain/style.md

Skills live in `skills/` (indexed in `skills/INDEX.md`). Project context lives in `projects/`. Before a long session ends, write a handoff in `handoffs/` using the template in `handoffs/README.md`.

## AI Engineer Workflow

Full playbook: `workflows/project-kickoff.md`. Templates: `templates/`.

- Write `ARCHITECTURE.md` before any code on a new project.
- Ask Cathy before choosing the stack, auth, database, state model, or a third-party tool. Do not pick silent defaults.
- Prefer live docs (MCP or official docs) over memory so APIs stay current.
- Never run destructive writes (DB migrations or drops, force pushes, prod deploys, bulk deletes) without Cathy's explicit approval.

This file is meant to be symlinked to `~/.claude/CLAUDE.md` so every local project inherits the same rules.
