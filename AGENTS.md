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
