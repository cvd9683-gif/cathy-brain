# Context sharing across Claude, Codex, ChatGPT, and Grok Bot

This repo (`cathy-brain`) is the shared source of truth. Every tool should read it and write updates back here. No tool should keep a conflicting second memory.

## Why this setup

Cathy saved several videos and notes about sharing context across tools:

- A private Markdown repo (this one) holds memory, taste, skills, project status, and session handoffs.
- Codex reads `AGENTS.md`. Claude Code reads `CLAUDE.md`, which imports `@AGENTS.md`.
- Grok Bot should connect this private GitHub repo.
- Optional later: Basic Memory MCP for search on top of these files; Linear MCP if she wants a shared task board.

Sources from the intake work: Instagram reel #40 (Linear MCP and other Claude Code tools), reel #33 (an Obsidian vault on GitHub as a second brain), reel #39 (a handoff file before `/clear`), and basicmemory.com, which Cathy texted Kia on Nov 5, 2026.

This private repo is already live. The Mac symlinks and Claude hook below have not been installed yet.

## Repo layout

- `about-me.md`, `style.md`, `AI-SLOP-RULES.md`: who Cathy is, how to write, and anti-slop rules
- `AGENTS.md` and `CLAUDE.md`: agent instructions
- `projects/`: one file per live project, with status and the next step
- `handoffs/`: end-of-session notes (goal, status, files, changes, what failed and why, next step)
- `skills/`: curated skill folders, indexed in `skills/INDEX.md`
- `workflows/`: concrete tool workflows, including this file and the Ohneis 3D guide

## Mac setup (not done yet)

Confirm with Cathy before changing files in her home directory. Then clone and symlink:

```bash
git clone https://github.com/cvd9683-gif/cathy-brain.git ~/cathy-brain && mkdir -p ~/.claude ~/.codex && ln -sfn ~/cathy-brain/CLAUDE.md ~/.claude/CLAUDE.md && ln -sfn ~/cathy-brain/skills ~/.claude/skills && ln -sfn ~/cathy-brain/AGENTS.md ~/.codex/AGENTS.md
```

Then merge `setup/claude-session-start-hook.json` into `~/.claude/settings.json` so each Claude Code session pulls the latest files.

## How each tool stays in sync

1. **Claude Code:** the symlinks above, plus the SessionStart hook. Claude Desktop or Claude web: add the same files to a Project, or connect this GitHub repo.
2. **Codex:** global `~/.codex/AGENTS.md` symlink. If a Codex version only loads a project-level file, also symlink `AGENTS.md` into that repo.
3. **ChatGPT:** paste or attach `AGENTS.md`, `style.md`, and `AI-SLOP-RULES.md` in Custom Instructions or a Project, and connect this GitHub repo if the connector is available.
4. **Grok Bot:** connect this private repo. Before AI work, read `about-me.md`, `style.md`, `AI-SLOP-RULES.md`, the matching `projects/` file, and the latest handoff. Write updates back here.

## Daily habit

End each long session with a handoff file in `handoffs/`. Then `/clear` or start a new chat, and point the next session at that file. Commit and push so every tool sees the same state.

## Optional upgrades

- Basic Memory MCP (https://basicmemory.com): search over these Markdown files instead of reading whole files.
- Linear MCP: a shared task board every agent can read and write, if Cathy wants tasks outside Markdown.

Do not install these until Cathy asks.
