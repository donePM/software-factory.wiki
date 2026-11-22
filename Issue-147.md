# Status snapshot for the mod view

The factory now writes its status as JSON to `.factory/status.json` in the main checkout. A later mod view can read this file to draw the state. Issue: #147.

## How to use it
1. Run any of these tools: `job_create`, `job_advance`, `job_sync`, `merge`, `cleanup`, or `status`.
2. Read `<root>/.factory/status.json`.

Git already ignores the file, because `.factory/.gitignore` ignores all files except a few exceptions.

## Fields
- `time`: the time of the snapshot, as an ISO string.
- `slots`: `used` (the number of running jobs) and `total` (`concurrency` from the config).
- `ready`: the number of ready issues in the queue.
- `running`: one entry for each running job, with `number`, `title`, `state`, `round`, and `reviewsDone`.
  - `round` is the `Round` value of `job.md`, or `null` if no `job.md` exists.
  - `reviewsDone` lists each routed reviewer that has a `round-<round>/review-<r>.md` file.
- `waiting`: one entry for each waiting issue, with `number`, `title`, `state`, `next`, and `link`.
  - `next` is the hint text of the `status` tool, without the label and without the PR link, for example `approved: /factory:merge 42`.
  - `link` is the PR URL if the PR is known. Otherwise it is the issue URL.
  - Conflict issues are waiting entries with state `conflict`.

## What changed
- New `plugins/factory/lib/view.ts` with the pure function `buildSnapshot`, and helpers that write the file.
- After a successful `job_create`, `job_advance`, `job_sync`, `merge`, or `cleanup`, `invoke` reads the queue again and writes the snapshot. This read keeps the project board off. It makes no `gh project` call and adds no Backlog card.
- The `status` tool writes the snapshot from the same data as its text. It reads the open factory issue list one time.
- The hint text of each waiting row now comes from one helper, `hintOf` in `lib/status.ts`. The text of the `status` tool does not change.
- Other tools, for example `queue` and `approve`, write no snapshot.

## Limits
- A failed snapshot never changes the tool result. This holds if the status read fails or the file write throws.
- A failed tool call writes no snapshot.
- Each refresh reads the backlog again. This can use more `gh` calls and make a tool call slower.
