# Finish jobs furthest right before a new issue starts

A plain `/factory:run` now finishes waiting jobs before it starts new work. Issue: #231.

## How to use it
1. Run `/factory:run`. If a job waits in `approved` or `needs-human`, no new issue starts.
2. Run `status`. The text says `New issues wait for #<a>, #<b>. Finish these jobs first.` It names the jobs and their next step.
3. Act on the job furthest right first, for example merge an `approved` job with `/factory:merge`.
4. To unblock a `needs-human` job, add a comment as the operator. The next `/factory:run` gives this job the free slot first.
5. To start one issue anyway, run `/factory:run <n>`. The hold does not apply to a named issue.

## What changed
- Order: `queue`, `status`, and the pipeline use one right-to-left order: `docs`, `approved`, `needs-human`, `review`, `build`, `needs-design`, `spec`, `fastlane`, `needs-info`, `intake`, ready. Jobs in the same state sort by issue number, lowest first.
- Hold: a job in `approved`, or a `needs-human` job that is not unblocked, holds new issues. `needs-info` and `needs-design` do not hold.
- `queue` returns a new field `heldBy` with the numbers of the holding jobs. With a holding job and no named issue, `next` is `[]`. `slots` is still `concurrency` minus the running jobs.
- Unblock: a `needs-human` job is unblocked when the operator comments after the stop comment (`Factory stopped: `) or the escalation. An operator update of the `spec` marker comment also unblocks it. Comments from the issue author or other users do not. Marker and stop comments do not.
- An unblocked job appears at the front of `ready` with `unblocked: true`. The pipeline resumes it like `/factory:run <n>` for a `needs-human` job: `job_sync`, `job_advance` with `to: build`, then the builder.
- If `queue` cannot read a `needs-human` ticket, the job stays in `waiting` and holds new issues. `queue` adds a warning with a `Fix:` line.
- `status` lists the `Waiting for you` rows right to left. With a hold and a ready issue, it shows the hold line in place of `Start the ready work with /factory:run`. Without a hold, the old hint stays.
- `pipeline.md`, the `run` skill, `README.md`, `docs/wiki/Pipeline.md`, `docs/wiki/Home.md`, and the `queue` tool description describe the rule.

## Limits
A holding job has no timeout. New work waits until a human acts on the job.
