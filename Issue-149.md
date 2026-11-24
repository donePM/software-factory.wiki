# Factory pane: slots, ready count and running jobs

The factory now has a pane in the terminal and in Claude Desktop. It shows the state of the factory at a glance. Issue: #149.

## How to use it
1. Start a session in a repo where the factory has written `.factory/status.json`. The pane opens by itself.
2. If the pane does not open, run `/factory-pane`.
3. If the terminal is too narrow, the status line shows `Factory pane: run /factory-pane to open it.` Run `/factory-pane`. The status line clears at the next pane render.
4. If no snapshot exists, the pane shows `No snapshot yet. Run /factory:status to write it.` Run `/factory:status`.

## What the pane shows
- A header with the repo and the slots, for example `Factory · o/r  2/3 slots`.
- The ready count, for example `Ready: 2`.
- A `Running` heading with one row for each running job, for example `#3 Add login  build R2  code ✓`.
  - A job with no round has no `R<n>` mark.
  - A job with no done review has no review mark.
- `No running jobs` when no job runs.

The pane shows issue titles as plain text. It reads only `.factory/status.json`. It runs no process and calls no `gh`.

## What changed
- The snapshot in `status.json` has a new field `repo`, for example `"o/r"`.
- New file `plugins/factory/lib/pane.ts` turns a snapshot into the pane rows.
- The mod registers the command `factory-pane` at session start. The command opens the pane with the title `Factory · <repo>`, or `Factory` with no snapshot. If the pane cannot be placed, the command returns the reason.
- Each write of `status.json` through the mod redraws a mounted pane.
- A bad or missing `status.json` never makes the pane fail.

## Not included yet
- The "done today" section.
- Open marks for reviewers that are not done.
- The waiting view for a job that needs a person.
- The `vscode` and `mobile` surfaces.
