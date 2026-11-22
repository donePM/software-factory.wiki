# Jobs in the docs state show as running (#136)

A job in the `docs` state now shows under "Running" in `status`. It also takes a slot in `status` and `queue`. Issue: #136.

## Cause
The merge closes the issue while its label is still `factory:docs`. The backlog read only open issues, so the job disappeared from the queue.

## What changed
- The backlog now makes two REST calls, in this order:
  1. open issues with the label `factory`
  2. closed issues with the labels `factory` and `factory:docs`
- Pull requests are dropped from both lists.
- `queue` lists a closed `docs` job in `running` and decreases `slots` by one. With the default concurrency of 4, `slots` is 3.
- `status` shows the job in the header count (for example `1/2 slots`) and in the `Running` section as `#<n> <title>  docs`.
- With `merge.auto: true` in `.factory/config.json`, the `approved` row reads `approved: the factory merges it` plus the PR link. It does not ask for `/factory:merge`.
- Without `merge.auto`, the `approved` row is the same as before: `approved: /factory:merge <n>` plus the PR link.

## Known limits
- An issue that closes between the two calls can show in both lists. The code has a `shortcut:` comment for a dedupe by number.
- With `merge.auto: true`, a failed merge leaves the job in `approved`. The row still says that the factory merges it. Run `/factory:merge <n>` to retry by hand.
