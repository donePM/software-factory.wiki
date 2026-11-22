# Retry a job after a failed wiki push

When the wiki push fails, the job stops in `needs-human` and its issue is closed. Now the factory shows the way to retry. Issue: #137.

## How to use it
1. Run `/factory:status`. The job is under "Waiting for you". The row shows the stop reason.
2. Fix the cause of the failed push.
3. Run `/factory:run` without an issue number.

The sweep at the start of the run moves the job back to `docs`. The documenter runs again and the wiki push runs again.

## What changed
- The stop comment after a failed wiki push now has a next step. After the line `Factory stopped: the wiki push failed: <error>` it adds `Fix the cause. Then run /factory:run without an issue number.`
- `/factory:status` now lists a closed `needs-human` issue. Its hint ends with `Then run /factory:run`, with no issue number. `queue` refuses a closed issue, so a number would fail. Open `needs-human` issues keep `/factory:run <n>`.
- To find these issues, the backlog now also reads closed issues with the labels `factory` and `factory:needs-human`. This is one more REST call.
- `job_advance` with `to: done` from a state other than `docs` still fails with `unsupported-target`. The fix text now says: `Use the merge tool for an open PR. For a merged PR, run /factory:run without an issue number.`
- `README.md` and the pipeline wiki page describe the retry step.

## Note
If you close a `needs-human` issue by hand to drop it, its PR is not merged. `status` still lists it. The sweep removes its job folder, but the label stays. Remove the `factory:needs-human` label by hand.
