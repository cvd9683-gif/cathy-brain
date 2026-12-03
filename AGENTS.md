# Cathy's agent instructions

This repo is the shared source of truth for Claude, Codex, ChatGPT, and Grok Bot. If a fact is not in this repo, it is not shared.

Read these files before you do any real work:

1. `about-me.md`
2. `style.md`
3. `AI-SLOP-RULES.md`
4. `skills/INDEX.md` when you need a skill, tool, or workflow
5. the matching file in `projects/` for the current work, if one exists
6. the latest file in `handoffs/` if one exists for this work

## Rules

- Follow `style.md` and `AI-SLOP-RULES.md` in every reply and every piece of UI or copy you produce.
- Do not invent facts about Cathy, her clients, or her projects.
- Before you build, ask for or reuse real references. Write one line of what you take and what you leave out from each.
- Do not build a whole product in one prompt. Work in named parts.
- When something is off, name the part, fix only that part, and show the change.
- Prefer skills listed in `skills/INDEX.md` and the folders in `skills/` when they match the task (unslop, avoid-ai-writing, motion, and so on).
- At the end of a long session, write or update a handoff in `handoffs/` using the template in `handoffs/README.md`. Then Cathy can `/clear` and continue from that file.
- When project status changes, update the file in `projects/`.
- Commit and push changes to this repo so every tool sees the same state.

## AI Engineer Workflow

On a new project, follow `workflows/project-kickoff.md`. Copy the files you need from `templates/` into the project.

- Write `ARCHITECTURE.md` (framework, database, auth, hosting, integrations) and get Cathy's sign-off before writing code. Template: `templates/ARCHITECTURE.md`.
- Lock visual rules in `DESIGN.md` before UI code. Template: `templates/DESIGN.md`. Follow `AI-SLOP-RULES.md` and start from `taste/` when a relevant file exists.
- Ask Cathy before choosing the stack, auth, database, state model, or a third-party tool. Do not pick silent defaults.
- Prefer live docs (MCP or official docs) over memory so APIs stay current.
- Never run destructive writes (DB migrations or drops, force pushes, prod deploys, bulk deletes) without Cathy's explicit approval.
- Start each feature from `templates/FEATURE-BRIEF.md`. Before a PR, use `templates/PR-CHECKLIST.md`.
