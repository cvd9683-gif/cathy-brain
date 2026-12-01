# Skills index

Curated public skills and repos for Cathy's AI tools. Skill folders in this directory are flattened (each one has a `SKILL.md`) so a symlink from `~/.claude/skills` to this folder works.

These are third-party works. Upstream licenses and READMEs are in `skills/_licenses/`. When a skill needs a full refresh, reinstall from the GitHub URL rather than editing a vendored copy in place.

Large binaries, `.git` folders, `node_modules`, and files over 500 KB were left out on purpose. For `taste-skill`, the photo and scene asset folders were also left out so the repo stays small. Get those from the upstream repo if a skill needs them.

## Copied into this repo

### Design and motion

| Skill folder | Purpose | Upstream |
|---|---|---|
| `animate`, `animate-expo`, `animation-performance`, `animation-vocabulary`, `apple-design`, `ask-emil`, `ask-sonner`, `break-ui`, `choreograph`, `emil-design-eng`, `find-animation-opportunities`, `gestures`, `improve-animations`, `learn-taste`, `mobile-native`, `pick-ui-library`, `prototype`, `remove-animations`, `review-animations`, `write-swift` | Emil Kowalski's motion and UI craft suite | https://github.com/emilkowalski/skills |
| `make-interfaces-feel-better` | UI polish: radius, optical alignment, shadows, icon motion | https://github.com/jakubkrehel/make-interfaces-feel-better |
| `taste-skill` | Anti-template frontend taste (assets omitted; see upstream for reference photos) | https://github.com/Leonxlnx/taste-skill |
| `frontend-design` | Frontend design skill | https://github.com/anthropics/skills |

### Anti-slop writing

| Skill folder | Purpose | Upstream |
|---|---|---|
| `avoid-ai-writing`, `avoid-ai-writing-router`, `ai-writing-detector`, `false-positive-reviewer`, `file-edit-in-place`, `preservation-verifier`, `voice-preserving-rewriter` | Audit and rewrite AI-sounding English | https://github.com/conorbronsdon/avoid-ai-writing |
| `humanizer` | Removes AI writing tells | https://github.com/blader/humanizer |

### Claude Code workflow

| Skill folder | Purpose | Upstream |
|---|---|---|
| `brainstorming`, `diagnosing-superpowers`, `dispatching-parallel-agents`, `executing-plans`, `finishing-a-development-branch`, `receiving-code-review`, `requesting-code-review`, `subagent-driven-development`, `systematic-debugging`, `test-driven-development`, `using-git-worktrees`, `using-superpowers`, `verification-before-completion`, `writing-plans`, `writing-skills` | Brainstorm, plan, execute, and review | https://github.com/obra/superpowers |
| `find-skills` | Find new skills | https://github.com/vercel-labs/skills |
| `skill-creator` | Create new skills | https://github.com/anthropics/skills |
| `claude-md-improver` | Improve `CLAUDE.md` files (from the official Claude plugins marketplace) | https://github.com/anthropics/claude-plugins-official |
| `caveman`, `cavecrew`, `caveman-commit`, `caveman-compress`, `caveman-discover`, `caveman-evidence-review`, `caveman-explore`, `caveman-help`, `caveman-learn`, `caveman-manage`, `caveman-optimize`, `caveman-review`, `caveman-setup`, `caveman-stats`, `investigate-first`, `lean-build`, `megacave`, `migration`, `safe-refactor`, `surgical-patch`, `ultracave`, `verify-and-stop` | Terse "caveman" output and related helpers | https://github.com/JuliusBrussee/caveman |
| `hud` | Status HUD for Claude Code | https://github.com/jarrodwatts/claude-hud |

### GSAP

| Skill folder | Purpose | Upstream |
|---|---|---|
| `gsap-core`, `gsap-frameworks`, `gsap-performance`, `gsap-plugins`, `gsap-react`, `gsap-scrolltrigger`, `gsap-timeline`, `gsap-utils` | GSAP animation skills (the repo Kia sent on Sep 22, 2026) | https://github.com/greensock/gsap-skills |

## Related public repos (not vendored here)

Install these from GitHub when the work needs them.

### Unslop and design systems

- https://github.com/heydamir/unslop
- https://github.com/erkamyaman/unslop-anything
- https://github.com/theclaymethod/unslop
- https://github.com/VoltAgent/awesome-design-md
- https://github.com/pbakaus/impeccable
- https://github.com/wheresryan22/anatomy (interactive exploded diagrams)

### Official plugins, browser, and references

- https://github.com/anthropics/claude-plugins-official (code-review, claude-md-management, plus Figma, Vercel, and Supabase marketplace plugins)
- https://github.com/microsoft/playwright-mcp
- https://github.com/mobbin/skills
- https://github.com/mobbin/mobbin-mcp-server

### Ohneis 3D stack

Full workflow: `../workflows/ohneis-3d-website-guide.md`

- https://github.com/ahujasid/mcp-for-blender (the guide also lists https://github.com/ahujasid/blender-mcp). Installer: `curl -LsSf https://www.mcp-for-blender.com/install.sh | sh`. Needs Blender 3.0+.
- https://github.com/microsoft/TRELLIS.2 (still assets only; do not use a fused image-to-3D mesh for parts that have to move)
- https://github.com/nerfstudio-project/nerfstudio

### Other tools from saved videos

Star counts and "free tokens" claims are the creators' claims, not verified here.

- https://github.com/DietrichGebert/ponytail
- https://github.com/cheaper-inference/OmniRoute
- https://github.com/addyosmani/agent-skills
- https://github.com/Yeachan-Heo/oh-my-claudecode
- https://github.com/Graphify-Labs/graphify
- https://github.com/manaflow-ai/cmux
- https://github.com/lucasrosati/claude-code-memory-setup

## Not found publicly

Kia told Cathy that many of his skills are ones he made, and that he documents them at "$20 per skill". These names were on his list and were not found as public repos: `motion-design`, `logo-generator`, `lieflat-less-ai-tone`, `council`, `distill`, `video` / `video-watch`, `asc-cli-usage`, `asc-submission-health`, `portfolio-case-study`. Do not invent stand-ins.

## How to add a new skill

1. Copy the skill folder (the directory that contains `SKILL.md`) into `skills/<skill-name>/`.
2. Leave out `.git`, `node_modules`, and files over 500 KB.
3. Add a row or bullet to this index with the exact GitHub URL.
4. Commit and push. Cathy's Claude Code `SessionStart` hook will pull the update on her Mac.
