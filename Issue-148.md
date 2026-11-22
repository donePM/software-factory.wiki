# One-line factory status under the prompt

The plugin shows the factory progress in one line under the prompt. You do not have to run `/factory:status` to see it. Issue: #148.

## How to use it
Do nothing. The line updates each time the `status` tool or a snapshot tool writes a new `status.json`. It works on the terminal and the desktop surface.

Example:

```
Factory 2/3 slots · #42 review R2 · #45 build R1 · 1 waits for you
```

## What the line shows
Parts are joined with ` · `, in this order:
1. `Factory <used>/<total> slots`.
2. One part for each running job: `#<number> <state> R<round>`. A job with no round shows `#<number> <state>`.
3. The number of waiting jobs: `1 waits for you`, or `<k> wait for you`. Rows with a conflict count as waiting.

The line is cleared when no job runs and no job waits. Ready tickets alone show no line.

## What changed
- `lib/view.ts` has a new pure function `statusLine(snapshot)`. It returns the text, or `undefined` when the factory is idle.
- `writeSnapshot` calls `ctx.status` with that text after it writes `status.json`.
- `lib/types.ts`: `Ctx` has a new optional field `status`.
- `hooks/tools.ts`: `makeCtx` sets `status` to `$.ui.status`.
- A failed status call does not fail the tool. The tool result and `status.json` stay the same.
- Tests in `plugins/factory/tests/view.test.ts` cover the format, the idle case, both surfaces, and a failing status call.

## Not checked
No test can see the paint on Claude Desktop. After the merge, run `/factory:run` in Claude Desktop and look for the line under the prompt.
