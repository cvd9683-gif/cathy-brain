# PR checklist: [PR title or branch]

Walk through this before opening or merging a pull request. Template source: `cathy-brain/templates/PR-CHECKLIST.md`.

- [ ] Matches `ARCHITECTURE.md` (stack, folder structure, non-goals). New stack choices are in the Decision log and Cathy approved them.
- [ ] Matches `DESIGN.md` when the change includes UI.
- [ ] Tests ran in this session and passed. Note the command and result below.
- [ ] Current APIs were checked against live docs (MCP or official docs), not model memory. No deprecated calls added.
- [ ] No unapproved destructive writes: no force pushes, no unapproved migrations or drops, no prod deploys, no bulk deletes.
- [ ] UI passes `AI-SLOP-RULES.md` (and a writing pass if copy changed).
- [ ] Scope stayed inside the feature brief. Unrelated refactors were left out.

## Verification notes

Command run:

Result:

Docs or MCP checked:

Anything Cathy still needs to approve:
