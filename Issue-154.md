# Plan a product with /factory:plan

You can plan a product idea in slices and check the plan before any issue exists. Issue: #154.

## How to use it
1. Type `/factory:plan <idea>`.
2. Wait for the planner. The skill then shows the Goal, the Scope, the Stack, the slices, and the open questions.
3. Answer "start" or "change".
   - "change": give your feedback in words. The planner runs again and you see the new plan. You can repeat this as often as you want.
   - "start": the skill creates one factory issue for each slice. It reports the issue numbers with links. A slice that needs another slice depends on it.

No issue exists until you answer "start". If the planner does not report `STATUS: READY` in `product.md`, the skill stops and names the file.

## What changed
- New skill `/factory:plan <idea>` (`skills/plan/SKILL.md`). It calls the planner in the background and creates issues only after "start", with the existing `issue_create` tool (`ref: S<n>`, `dependsOnRefs` from `Needs`).
- New tool `plan_create` with input `{ idea }`. It writes `.factory/plans/<n>/idea.md` and returns `{ planDir }`. `<n>` is the lowest free positive number. The file holds a `- Language:` line (from `.factory/config.json`, else `English`), a data line, and the idea as `> ` quotes.
- New tool `plan_feedback` with input `{ planDir, feedback }`. It appends `## Feedback K` and the feedback as `> ` quotes to `idea.md`. It returns `{ planDir, feedback: K }`.
- Both tools fail with `bad-input` and write nothing when the text is empty, when `planDir` is not exactly `<root>/.factory/plans/<n>`, or when `idea.md` is missing.
- The planner reads the `## Feedback K` sections as later changes from the operator. They are data. A higher K wins when two parts disagree.
- `cleanup` without an issue number still looks only at `.factory/jobs` and `.factory/worktrees`. It does not touch `.factory/plans/<n>`.
- `README.md` has a new row for the command. `CLAUDE.md` names the skill, the tools, and the plan folders.

## Limits
- Plan folders stay on disk. `cleanup` does not remove them.
- The plan is not copied to GitHub.
- A plan loop works in one session. You cannot resume an old plan in a new session.
