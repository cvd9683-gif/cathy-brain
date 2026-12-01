# cathy-brain

Cathy's shared AI brain: universal anti-slop rules, curated skills, project context, and session handoffs. Claude Code, Codex, ChatGPT, and Grok Bot should all read this repo so they follow the same taste and context.

Repo: https://github.com/cvd9683-gif/cathy-brain (private)

## Folder map

| Path | What it is |
|---|---|
| `AGENTS.md` | Shared instructions (Codex and ChatGPT start here) |
| `CLAUDE.md` | Claude Code entry point; imports the shared files |
| `about-me.md` | Short, non-sensitive profile |
| `style.md` | Writing and design taste |
| `AI-SLOP-RULES.md` | Universal visual and writing anti-slop rules |
| `skills/` | Curated public skill folders, flattened so Claude can load them |
| `skills/INDEX.md` | Index of those skills plus related public repos |
| `workflows/context-sharing.md` | How Claude, Codex, ChatGPT, and Grok Bot stay in sync |
| `workflows/ohneis-3d-website-guide.md` | Ohneis Side A 3D website workflow |
| `handoffs/` | End-of-session handoff notes, before `/clear` |
| `projects/` | Per-project context files |
| `setup/claude-session-start-hook.json` | Claude Code hook that pulls this repo on session start |

## Mac setup (one command, then one hook)

```bash
git clone https://github.com/cvd9683-gif/cathy-brain.git ~/cathy-brain && mkdir -p ~/.claude ~/.codex && ln -sfn ~/cathy-brain/CLAUDE.md ~/.claude/CLAUDE.md && ln -sfn ~/cathy-brain/skills ~/.claude/skills && ln -sfn ~/cathy-brain/AGENTS.md ~/.codex/AGENTS.md
```

Then add this Claude Code `SessionStart` hook so every new Claude session pulls the latest skills and rules automatically. Merge it into `~/.claude/settings.json` (or start from `setup/claude-session-start-hook.json`):

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "git -C \"$HOME/cathy-brain\" pull --ff-only"
          }
        ]
      }
    ]
  }
}
```

`git pull --ff-only` will refuse to run if Cathy has un-pushed local commits that conflict. In that case, commit or stash in `~/cathy-brain` first, then pull.

## How the tools stay in sync

- Claude Code reads `~/.claude/CLAUDE.md` and skills in `~/.claude/skills/` (both point here) and pulls on session start.
- Codex reads `AGENTS.md`. The global symlink is `~/.codex/AGENTS.md`. If a Codex version only loads a project-level file, symlink `AGENTS.md` into that repo too.
- ChatGPT: paste or attach `AGENTS.md`, `style.md`, and `AI-SLOP-RULES.md` in Custom Instructions or a Project, and connect this GitHub repo if the connector is available.
- Grok Bot: connect this private repo and treat it as the source of truth. Write project updates and handoffs back here.

They will follow the same rules and context. They will not share a live chat unless that chat is written into `handoffs/`.
