# Project kickoff: AI engineer workflow

Use this playbook on a new project, or when starting a major feature on an existing one. Copy the templates from `templates/` into the project, fill them in with Cathy, then write code.

Source: Instagram reel by @corespear, "From Vibe Coder to AI Engineer Taking Control of Your Development Workflow" (Nov 9, 2026).

Related skills already in this repo: `writing-plans`, `executing-plans`, `test-driven-development`, `verification-before-completion`, `requesting-code-review`, `anti-ui-slop`. Use those when they match the step. Do not skip this playbook because a skill also exists.

## 1. Lock the stack in `ARCHITECTURE.md` before writing code

Do not start with "build me a SaaS." Write the architecture first.

1. Copy `templates/ARCHITECTURE.md` to the project root as `ARCHITECTURE.md`.
2. Fill in Goal, Stack (Framework, Database, Auth, Hosting, Integrations), Folder structure, and Non-goals with Cathy.
3. Get her sign-off. Then write code that follows this file.
4. When a later decision changes the stack, update the Decision log. Do not silently drift.

If Cathy has not chosen a stack item, ask. Do not pick a default and keep going.

## 2. Set project visual rules in `DESIGN.md`

Lock typography, color, spacing, and component conventions before any UI code. Without a plan, the agent copies its defaults (Inter, Geist, purple gradients, and so on).

1. Copy `templates/DESIGN.md` to the project root as `DESIGN.md`.
2. Pick at least three real references with Cathy. For each one, write one line of what you take and what you leave out. Start from `taste/` when a relevant file exists.
3. Cathy chooses fonts and colors. The agent may offer variants. Lock the chosen tokens into `DESIGN.md`.
4. Follow `AI-SLOP-RULES.md` on every UI pass. A project's `DESIGN.md` wins when it conflicts with a default in that list.

## 3. Ground the agent in live docs via MCP

Prefer live official docs over model memory so the agent uses current APIs, not deprecated ones from training data.

Cathy already has **Vercel** and **Figma** MCP servers. Use those for Vercel platform docs and Figma files.

For library and framework docs, add Context7 (once per machine):

```bash
claude mcp add context7 -- npx -y @upstash/context7-mcp
```

When looking up an API or package, tell the agent to use Context7 (or the official docs MCP) instead of guessing. If no MCP covers the tool, open the official docs and quote the current signature.

## 4. Kick off features with a structured brief

Do not hand the agent a one-line "add X." Start each feature from `templates/FEATURE-BRIEF.md`, copied into the project or the handoff:

- **Context:** what exists today and which files or APIs matter
- **Task:** the change, in concrete terms
- **Constraints:** what must stay the same, what is out of scope, which architecture and design rules apply
- **Expected output:** files, behavior, tests, and what Cathy should review

Keep the brief short enough to scan. Then implement in named parts. Use `writing-plans` when the work is multi-step.

## 5. Ask before deciding

At architecture or product decision points, stop and ask Cathy. The agent provides context and options. Cathy makes the choice.

Ask before choosing or changing:

- Framework or language
- Database or data store
- Auth strategy
- State or cache model
- Third-party tools, queues, or paid APIs
- Hosting or production deploy target

Do not pick a silent default ("Claude chooses") and bury it in the code. Write the decision into `ARCHITECTURE.md` after she answers.

## 6. Destructive-write approval gate

Never run a destructive write without Cathy's explicit approval. This includes:

- Database migrations, schema changes, and drops
- `git push --force` / `git push -f`
- Production deploys
- Bulk deletes (`rm -rf` and similar)

A line in this repo is not enough on its own. Claude Code enforces permissions in `~/.claude/settings.json`. Confirm with Cathy before changing that file, then merge the `ask` rules below into her existing settings (keep the SessionStart hook in `setup/claude-session-start-hook.json`; do not overwrite the whole file).

```json
{
  "permissions": {
    "ask": [
      "Bash(git push --force *)",
      "Bash(git push -f *)",
      "Bash(git push * --force *)",
      "Bash(git push * -f *)",
      "Bash(rm -rf *)",
      "Bash(prisma migrate *)",
      "Bash(npx prisma migrate *)",
      "Bash(supabase db *)",
      "Bash(drizzle-kit *)",
      "Bash(npx drizzle-kit *)",
      "Bash(vercel --prod *)",
      "Bash(vercel deploy --prod *)",
      "Bash(wrangler deploy *)"
    ]
  }
}
```

These rules prompt her for approval. They do not silently block a command she has just approved. Add project-specific migrate or deploy commands to `ask` when a stack is not in this list. `deny` is checked before `ask`; only use `deny` for commands that should never run.

## 7. PR, tests, and review

Before opening or merging a PR, walk through `templates/PR-CHECKLIST.md`:

- The change matches `ARCHITECTURE.md` and `DESIGN.md`
- Tests ran and passed
- APIs were checked against current docs, not memory
- No unapproved destructive writes or migrations
- UI passes `AI-SLOP-RULES.md`

Use `verification-before-completion` and `requesting-code-review` when they apply. Write or update a handoff in `handoffs/` at the end of a long session.
