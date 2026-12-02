# Status

`/factory:status` shows the free slots and the ready, running, and waiting jobs.
Go back to [Home](Home).

## Running jobs

A job in `intake`, `spec`, `build`, `review`, or `docs` is running. It takes a slot.
The merge closes the issue while the documenter runs.
The factory also reads closed issues with the label `factory:docs`.
Thus a docs job shows under Running, and the queue counts its slot.

## Waiting jobs

A job in `needs-info`, `needs-human`, or `approved` waits.
With `merge.auto: true`, the `approved` row says that the factory merges the job.

A failed wiki push sets a closed job to `needs-human`.
The factory also reads closed issues in this state.
The row of such a job tells you to run `/factory:run` without an issue number.

## Factory pane

The factory pane shows the snapshot in `.factory/status.json`.
It reads only local files and calls no remote service.
Each waiting row of the snapshot has a `command` field. The value is a string or `null`.

| State | `command` |
|---|---|
| `approved` | `/factory:merge <n>`, or `null` with `merge.auto: true` |
| `needs-human` | `/factory:run <n>`, or `/factory:run` for a closed issue |
| `conflict` | `/factory:run <n>` |
| `needs-info`, `needs-design`, other states | `null` |

The pane shows one view at a time:
1. `.factory/config.json` is missing: the row "Setup is not complete. Run /factory:setup." and a button that copies `/factory:setup`. This check does not look at labels, board, or stacks.
2. `config.json` exists and `status.json` is missing or not JSON: the row "No snapshot yet. Run /factory:status to write it."
3. One or more jobs wait: the header, then the waiting job with the lowest issue number. It shows `#<n> <title> · waits for you`, the next-step text, a link, and a button with the command. A job with `command: null` has no button. Each other waiting job gets one line `#<n> <command>`, or `#<n> <next>` without a command.
4. No job waits: the header, the ready count, and the running jobs. With no running job, a button copies `/factory:run` when `ready > 0`. With `ready = 0`, the pane shows "Nothing to do." and a button `/factory:add <text>` that copies `/factory:add ` with a space at the end.

In view 4, the pane also shows the section "Done (today N)" below the running jobs.
It has one row `#<n> <title>` for each job that was closed since local midnight.
With no such job, the section is absent. When the read of the closed jobs fails, the section is absent too.
With the wiki docs target, the close time of the issue stands for the time of `done`.

A press on a button copies the text to the clipboard of the surface of the press.

## Factory widget

The session start and `/factory-pane` ask for the pane with `placement: 'widget'`.
A surface with no widgets (terminal, VS Code) ignores this request and shows the full pane as before.
The Claude Desktop app shows a compact widget. You expand it to get the full pane.

The widget shows text only. It has no button and no link, because a click possibly does not reach a widget.
It shows these rows:
1. `.factory/config.json` is missing: only "Setup is not complete. Run /factory:setup."
2. `config.json` exists and there is no valid snapshot: only "No snapshot yet. Run /factory:status to write it."
3. Otherwise, the counts row `<used>/<total> slots · <n> running · <m> waiting`.
4. Then a row `Next: <command>`:
   - Jobs wait: `#<n> <command>` of the waiting job with the lowest number. Without a command, it shows the next-step text.
   - No job waits and no job runs: `/factory:run` when `ready > 0`, else `/factory:add <text>`.
   - Jobs run and no job waits: no `Next` row.

The pane in the dock and inline placement does not change.

## Changes
- #136: show jobs in the `docs` state as running, and count their slot.
- #137: show a closed job after a failed wiki push, with the retry step.
- #150: show the next human step, link, and copy button in the pane.
- #151: add a compact text widget for the Desktop app.
- #232: show the jobs done today in the factory pane.
