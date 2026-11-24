# Set the Priority of a new issue with issue_create

The `issue_create` tool can now set the Priority field of each new issue. The queue then ranks the issue by that priority without a manual `gh api` call. Issue: #233.

## How to use it
1. In `/factory:add`, `/factory:plan`, or `/factory:audit`, name a priority for an item. For example, say "make it urgent".
2. The skill passes `priority` for that item. The allowed values are `Urgent`, `High`, `Medium`, and `Low`.
3. If you name no priority, the skill passes none. The issue keeps the medium rank of the queue.

Tool input example:

```json
{ "items": [{ "title": "Fix login", "body": "...", "priority": "Urgent" }] }
```

## What happens on errors
- An unknown `priority` value gives `bad-input`. The tool creates no issue.
- If the Priority write fails, the issue stays created. The tool goes on with the next items. The result is `{ created, warnings }`.
- The warning has this form: `#<n>: Priority <name> not set: <error message>`. Set the field by hand for that issue.
- This also applies with `park: true`. Priority warnings come before board warnings.
- A missing org field named `Priority` gives a warning only.

## What changed
- `issue_create` items accept `priority`. The tool schema limits it to the four names.
- `PRIORITIES` in `lib/github.ts` is now exported. It is the one source of the four names.
- The tracker has a new method, `setPriority(n, name)`. It looks up the org issue field `Priority`. Then it writes the option name, for example `"High"`, never the option ID.
- Each `setPriority` call makes one field lookup. This is a known shortcut.
- The skills `add`, `plan`, and `audit` have a new line about `priority`. Their warning line now names board and Priority problems.
- Tests cover the call, the missing priority, the failed write, the unknown value, and the skill text.
