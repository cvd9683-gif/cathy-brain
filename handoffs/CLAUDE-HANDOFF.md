# Handoff for Claude: one shared context, anti-slop rules, and skills

The shared repo is already live and private:

https://github.com/cvd9683-gif/cathy-brain

Paste this file into Claude Code or a Claude Desktop project if you need a walkthrough of the remaining Mac and tool setup. Do not create a second brain repo. Do not invent a second set of taste rules. Confirm each machine change with Cathy before you edit files in her home directory.

Related files in this repo: `AGENTS.md`, `CLAUDE.md`, `about-me.md`, `style.md`, `AI-SLOP-RULES.md`, `skills/INDEX.md`, `workflows/context-sharing.md`, `workflows/ohneis-3d-website-guide.md`, `handoffs/README.md`, `projects/README.md`, `setup/claude-session-start-hook.json`.

---

## 1. Prompt / instructions for Claude

Cathy Doss is a product designer and NYU ITP graduate student. She is President of the NYU ITP UX Club. She wants to build mainly with you (Claude, including Claude Code and Claude Desktop). She also uses ChatGPT / Codex and Grok Bot. She wants all three to operate the same way: one shared context, the same global anti-slop rules, and a shared skill set.

The source of truth is always this repo, not a vendor's built-in memory.

After you read this file:

1. Restate the goal in a few short sentences and wait for her to confirm.
2. Work through Section 7 (the checklist) in order. Ask before you write files or change files in her home directory.
3. Follow `style.md` and `AI-SLOP-RULES.md` in every reply: no em dashes, no AI filler, no chatbot closings, plain wording, bold only for key details.
4. If a step differs by tool (Claude vs Codex vs ChatGPT vs Grok Bot), say so clearly.

---

## 2. Shared context (already created)

`cathy-brain` already holds Cathy's profile, taste, anti-slop rules, project notes, session handoffs, and curated skills.

### 2.1 Clone path

On her Mac, clone to `~/cathy-brain`:

```bash
git clone https://github.com/cvd9683-gif/cathy-brain.git ~/cathy-brain
```

### 2.2 Global Mac setup (Claude Code and Codex)

One command for the symlinks:

```bash
git clone https://github.com/cvd9683-gif/cathy-brain.git ~/cathy-brain && mkdir -p ~/.claude ~/.codex && ln -sfn ~/cathy-brain/CLAUDE.md ~/.claude/CLAUDE.md && ln -sfn ~/cathy-brain/skills ~/.claude/skills && ln -sfn ~/cathy-brain/AGENTS.md ~/.codex/AGENTS.md
```

Skip the `git clone` portion if `~/cathy-brain` already exists.

- `~/.claude/CLAUDE.md` should point at this repo's `CLAUDE.md`, which imports `@AGENTS.md`, `@AI-SLOP-RULES.md`, `@about-me.md`, and `@style.md`.
- `~/.claude/skills` should point at `~/cathy-brain/skills`. Skill folders in that directory are flattened (each folder has a `SKILL.md`) so Claude Code can load them.
- `~/.codex/AGENTS.md` should point at `~/cathy-brain/AGENTS.md`. Verify in her Codex version that this global file is actually loaded. If it is not, symlink `AGENTS.md` into each working repo instead.

### 2.3 SessionStart auto-pull hook

Add this to `~/.claude/settings.json` so every new Claude session pulls the latest brain automatically. A ready-to-merge copy lives at `setup/claude-session-start-hook.json`.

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

`git pull --ff-only` refuses to run if local commits conflict. If that happens, commit or stash in `~/cathy-brain` first, then pull.

### 2.4 ChatGPT / Codex and Grok Bot

**ChatGPT (chat, not the Codex CLI):**
- Put the text of `AGENTS.md`, plus short versions of `about-me.md`, `style.md`, and `AI-SLOP-RULES.md`, into Custom Instructions ("How should ChatGPT respond?").
- If she has a ChatGPT Project, add the `cathy-brain` files there too, or connect GitHub if that connector is available on her plan.
- Custom Instructions have a character cap, so they should say: "Follow my cathy-brain repo. Rules are in AGENTS.md, style.md, and AI-SLOP-RULES.md. Do not invent a second set of tastes." Then paste the rules if they fit, or attach the files in a Project.

**Grok Bot:**
- Connect the private `cathy-brain` repo.
- Save a standing instruction or memory: "Before AI or design work, read the cathy-brain repo (about-me.md, style.md, AI-SLOP-RULES.md, the matching projects/ file, and the latest handoff). Write updates back to projects/ and handoffs/. Follow those rules in every reply."
- Grok Bot should not keep a conflicting second memory. The repo wins.

### 2.5 Optional MCPs (add after the repo works on her Mac)

- **Basic Memory** (https://basicmemory.com): shared memory in plain Markdown, with an MCP server that works with Claude, ChatGPT, Codex, and Cursor. Install only if Cathy wants search on top of `cathy-brain`.
- **Linear MCP:** a shared task board every agent can read and write. Add this if she wants tasks in Linear rather than only in `projects/` Markdown.
- **Blender MCP** (for 3D work from the Ohneis guide): https://github.com/ahujasid/mcp-for-blender. macOS install: `curl -LsSf https://www.mcp-for-blender.com/install.sh | sh`. Then fully quit and reopen Claude, open Blender, and run the test-cube prompt in Section 5. Needs Blender 3.0+.
- Later, if she wants them: Playwright MCP (https://github.com/microsoft/playwright-mcp), Mobbin MCP (https://github.com/mobbin/mobbin-mcp-server).

### 2.6 Daily habit

End long sessions with a new or updated file in `handoffs/` (template in `handoffs/README.md`), then `/clear` or start a fresh chat, and point the next session at that file. Commit and push `cathy-brain` so Claude, Codex, and Grok Bot all see the same state.

---

## 3. Universal anti-slop rules

The live rules file is `AI-SLOP-RULES.md` in this repo. Do not keep a second copy of the rules in chat memory. Read that file.

Short version:

- Visual: no default purple-blue gradients, glowing blobs, bento grids, 3-card feature rows, Lucide-for-everything, sparkle AI icons, or Inter / Geist / Space Grotesk defaults. No fake testimonials.
- Writing: no em dashes, no "it's not X, it's Y", no AI filler words, no chatbot openers.
- Process: start from real references, let Cathy pick fonts and colors and lock them into a Figma plan or `DESIGN.md`, build named parts, and run an unslop plus writing pass before shipping.

---

## 4. Curated skills and repos

Copied, lightweight skill folders already live in `skills/` and are listed in `skills/INDEX.md`. Prefer those local folders, or reinstall from the GitHub URLs in the index if a skill needs a full upstream refresh (some image-heavy assets were left out on purpose so this repo stays small).

Install pattern for Claude Code, if needed: `npx skills add owner/repo`, or rely on the `~/.claude/skills` symlink.

Start-with-these skills already in this repo include `avoid-ai-writing`, `make-interfaces-feel-better`, Emil Kowalski's motion suite, `taste-skill`, `frontend-design`, `superpowers`, `find-skills`, and `skill-creator`.

Unslop repos to install from GitHub when needed (not vendored here):

- https://github.com/heydamir/unslop
- https://github.com/erkamyaman/unslop-anything
- https://github.com/theclaymethod/unslop

See `skills/INDEX.md` for the full list, including GSAP, Anatomy, official Claude plugins, the Ohneis 3D stack, and Kia skills that were not found publicly.

---

## 5. Ohneis guide summary

The full writeup is `workflows/ohneis-3d-website-guide.md`. Andries used these five steps to build Side A, a 3D music site where you scroll a shelf and click a disc into a player. If you only read one thing, read the one rule.

**The one rule:** Generated 3D models sit still. Built objects move. Image-to-3D gives one fused shape. A site needs separate, named parts.

**Opening prompt:**
> Before we build anything, write me a five step plan for a 3D website about [your idea]: references, design plan, objects, interactions, covers. Ask me three questions first.

**Step 1, references:** Pick a few sites you love. Take animation from one, layout from another, type from a third. Follow-up: "Before you build, tell me in one line what you take from each site and what you leave out."

**Step 2, Figma:** Plan the look before any code. Claude copies a plan. Without one, it copies its defaults. Prompt: "Here are my Figma boards. Pull out every colour as hex, every font with size and weight, and the spacing. Use only these in the code." (Side A's own look is not automatically Cathy's.)

**Step 3, Claude + Blender MCP:** First prove the connection with a brushed-metal test cube rendered from three angles. Then build each object as separate, named parts. Follow-up: open the lid 90 degrees and spin the disc, to prove each part moves on its own.

**Step 4, Three.js:** "Load my GLB files and keep every named part separate. On the shelf, scroll moves the row. Click the centre item and it flies into its player." Plan close-ups like a camera operator.

**Step 5, covers:** Generate real covers with one art direction, not placeholders.

**When it breaks:** (1) one prompt for the whole site, (2) objects built as one merged mesh, (3) no plan, so Claude falls back to its defaults. Fix prompt: "Something looks off. Don't rewrite everything: tell me which part causes it, fix only that part and show me the change."

**Paywalled:** skool.com/ohneis652. That course was not opened. Do not guess its contents.

These 3D prompts are for when Cathy builds a Side A-style site. The process rules (references first, lock a plan, named parts, fix only the broken part) are already in `AI-SLOP-RULES.md`.

---

## 6. Platform parity

**What should be identical across Claude, ChatGPT / Codex, and Grok Bot**

- The `cathy-brain` files: `about-me.md`, `style.md`, `AI-SLOP-RULES.md`, `projects/`, `handoffs/`, and the skill folders in `skills/`
- Taste, writing voice, and unslop rules
- The habit of writing a 6-point handoff at the end of a long session
- Project status (one Markdown file per project, not three conflicting memories)

If these terms live in `cathy-brain` and each tool is pointed at this repo, they should operate the same on tone, taste, and context. They will not be the same model, and they will not share a live chat transcript unless that transcript is written into `handoffs/`.

**What is a little different (how each tool loads the same files)**

| | Claude Code / Desktop | ChatGPT / Codex | Grok Bot |
|---|---|---|---|
| Rules file | `CLAUDE.md` points at `@AGENTS.md` and the other shared files. Also `~/.claude/CLAUDE.md` for every project. Desktop uses a Project with the same files. | Codex reads `AGENTS.md` in the repo, and `~/.codex/AGENTS.md` if that path is supported. ChatGPT uses Custom Instructions plus a Project or GitHub connector. | Standing instruction or memory, plus the GitHub connector on this repo. |
| Skills | `~/.claude/skills/` (symlink to `cathy-brain/skills/`) or `npx skills add`. Plugins via `/plugin`. | Codex can use repo-local skills; confirm the current skills directory in her Codex docs. ChatGPT does not load `SKILL.md` the same way; attach or paste the relevant skill, or use a connector if she has one. | Can read the skill Markdown from the GitHub repo when the task matches. It does not auto-register Claude plugins. |
| MCPs | First-class in Claude Desktop and Claude Code (Blender, Basic Memory, Linear, Playwright, and so on). | Codex can use MCP if configured. ChatGPT support depends on her plan and apps. | Uses its own connectors (GitHub is already available). Linear or Blender MCP may not be available in the same form. |
| Memory writes | Commit back to `cathy-brain`. | Same. Do not rely on ChatGPT "memory" as the source of truth. | Same. Write handoffs and project updates back to the repo. |

When in doubt: if it is not in `cathy-brain`, it is not shared.

---

## 7. Remaining setup checklist

The private repo is already created, seeded, and pushed. Work the rest in order with Cathy. Check each box only after it is done. Ask her before any install or home-directory change.

1. Confirm she wants this Mac setup, and confirm the clone path (`~/cathy-brain`).
2. Ask the missing `about-me.md` questions (what she is great at, what she wants help with, tools, taste references). Do not invent answers. Update the file and commit.
3. Clone https://github.com/cvd9683-gif/cathy-brain to `~/cathy-brain` if it is not already there.
4. Create the symlinks in Section 2.2: `~/.claude/CLAUDE.md`, `~/.claude/skills`, and `~/.codex/AGENTS.md`.
5. Add the `SessionStart` auto-pull hook from Section 2.3 to `~/.claude/settings.json`.
6. Verify in her Codex version that `~/.codex/AGENTS.md` is actually loaded. If it is not, symlink `AGENTS.md` into each working repo instead.
7. Claude Desktop: create a Project and attach or connect `cathy-brain`.
8. ChatGPT: paste the Custom Instructions from Section 2.4, and add the files to a ChatGPT Project (or connect GitHub).
9. Grok Bot: connect this private repo and save the standing instruction from Section 2.4.
10. Optional, only if she wants them now: Basic Memory MCP, Linear MCP, Blender MCP (then run the brushed-metal test cube).
11. Shared test: in Claude, in Codex or ChatGPT, and in Grok Bot, ask the same question, for example "What writing and UI rules do you follow for me, and what is the status of [project]?" All three should cite `cathy-brain` and give the same rules. If one cannot see the repo, fix that tool before adding more skills.
12. Show her the end-of-session habit: write a 6-point handoff, `/clear` or start a new chat, then "Read the handoff file and continue from the next step."
13. If she wants to start a Side A-style 3D site, use Section 5: three references first, then a Figma plan, then Blender MCP with named parts. Do not open or invent the paid Skool course content.
14. If a new skill arrives (Instagram link, repo, or rule), add it to `skills/` and update `skills/INDEX.md`, then commit and push so the SessionStart hook picks it up on her Mac.
15. If anything fails (permissions, a path Codex ignores, a GitHub connect error), stop, tell her exactly what failed, and do not invent a workaround that splits context into a second store.
