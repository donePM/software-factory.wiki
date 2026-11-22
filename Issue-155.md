# /factory:plan: park the issues and skip duplicates

`/factory:plan` now accepts `--park` and searches for duplicates before it creates issues. Issue: #155.

## How to use it
1. Type `/factory:plan <idea>`. Add `--park` if the issues must stay out of the queue.
2. Read the plan. It shows the Goal, the Scope, the Stack, the slices, the possible duplicates, and the open questions. It also says if the issues are parked.
3. Answer "change" with your feedback to get a new plan. Reword a slice this way if a hit is a false duplicate.
4. Answer "start" to create the issues.

## What changed
- `argument-hint` of the skill is now `<idea> [--park]`. The skill removes `--park` from the idea and remembers it.
- Before it shows the plan, the skill calls `issue_search` once for each slice. It shows each hit, open or closed, as a possible duplicate with its number and title. It creates no issue in this step.
- On "start", the skill leaves out each slice with a possible duplicate. When the flag was set, it passes `park`, so the issues get no `factory` label.
- A slice that needs a left-out slice gets `dependsOn` with the number of the duplicate issue (the first hit), not a `dependsOnRefs` entry.
- If every slice has a possible duplicate, the skill calls no `issue_create` and tells you so.
- The skill still creates issues only in the "start" step. Each issue has `ref: S<n>` and `dependsOnRefs` from its `Needs` list.
- The `/factory:plan` row in `README.md` shows `[--park]` and the duplicate rule.
- `plugins/factory/tests/agents.test.ts` has new tests for the park flag, the duplicate search, and the left-out slices.

## Notes
- Keyword search can give false hits. A slice "Add a login page" can match a closed issue "Fix the login page". The skill then skips that slice. Answer "change" to reword it.
- The skill gives no `factory` label to a duplicate. Do this by hand if you want it.
