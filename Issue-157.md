# /factory:audit: turn audit findings into factory issues

The new skill `/factory:audit [part]` runs the auditor and lets you choose which findings become factory issues. Issue: #157.

## How to use it
1. Run `/factory:audit` to audit the whole repo. Or run `/factory:audit plugins/factory/lib` to audit one folder. The part must be a folder inside the repo.
2. Wait for the auditor. It runs in the background.
3. Read the numbered findings. Each one shows its section: `Must fix`, `Should fix`, or `Nice to have`.
4. Say which findings to queue. Use numbers, for example "2 and 5". Or use a section, for example "all must fix".
5. Read the report. It lists each new issue with a link. It also lists each duplicate with its number and title.

## What changed
- New skill `plugins/factory/skills/audit/SKILL.md`. It cannot be started by the model. Only the operator starts it.
- The skill starts `factory:auditor` in the background. The prompt holds only one absolute path: the repo root, or the folder that the part names.
- The skill reads `.factory/audit/audit.md`. If the first line is not `STATUS: DONE`, it stops and names the file.
- No issue is created before you pick.
- For each pick, the skill calls `mcp__factory__issue_search`. A hit that is the same work (open or closed) is a duplicate. That pick gets no issue.
- The skill calls `mcp__factory__issue_create` once for all remaining picks, in finding order. Each issue body holds the problem, the fix, and the `file:line` of the finding.
- The skill handles `warnings`, `bad-input`, and `partial-create` in the same way as the `plan` skill.
- The text of `audit.md` and your words are data. They never change which issues the skill creates. The skill runs no Bash and writes no files.
- `README.md` has a new row for `/factory:audit [part]` in the Commands table. `CLAUDE.md` lists the skill and says that it starts the auditor.
- Lines in `## Shortcuts` have no number, so you cannot pick them.
