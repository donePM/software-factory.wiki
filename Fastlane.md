# Fastlane

The fastlane is a short way for a small, low-risk job.
It has no spec, no review rounds, and no approver.
Go back to [Home](Home).

## When a job takes the fastlane

The intake agent decides the lane.
For a small, low-risk job, it writes `LANE: fastlane` on the fourth line of `intake.md`.
It also writes a `## Fastlane plan` section with the steps of the change.
Then `job_advance` moves the job from `intake` to `fastlane`.

## How it works

1. The `fastlane` agent runs only the steps of the `## Fastlane plan`.
   It commits the change on the job branch and writes `fastlane.md`.
2. The gate runs as round `fastlane`. It writes `<jobDir>/fastlane/checks.md`.
3. When the gate passes, `job_advance` with `to: approved` pushes the branch and opens the PR.
4. A human merges the PR with `/factory:merge <n>`, as for each other job.

## Diff limit

The fastlane gate also checks the size of the diff:

| Key in `.factory/config.json` | Default | Meaning |
|---|---|---|
| `fastlane.maxFiles` | `3` | The maximum number of changed files. A binary file counts as a file. |
| `fastlane.maxLines` | `30` | The maximum number of added plus deleted lines. |

These files also break the limit:
- A migration: a path with a `migration/`, `migrations/`, or `migrate/` folder.
- A dependency file: `package-lock.json`, `npm-shrinkwrap.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock`, `bun.lockb`, `composer.lock`, `Cargo.lock`, `go.mod`, `go.sum`, `Gemfile`, `Gemfile.lock`, `poetry.lock`, `uv.lock`, `Pipfile`, `Pipfile.lock`, and `requirements*.txt`.

A break of the limit gives a `## Fastlane limit` section in `checks.md`.
Then `job_advance` with `to: spec` sends the job to the regular process.
The commit stays on the branch.

## Other failures

- Another gate failure sends the job to `needs-human`.
- When you resume a stopped fastlane job, it goes to `spec` and takes the regular process.
- A sync conflict with the base branch during the merge of a fastlane job stops with the error `sync-conflict-stop`. The job goes to `needs-human`.

## Dependabot updates

A Dependabot patch or minor update with green CI takes the fastlane.
For such a job, the limit counts only the commits after the head of the Dependabot PR.
The [PR tickets](PR-Tickets) page has the details.

## Limits

- The fastlane has no reviewer and no approver. Only the gate and the human check the change.

## Changes
- #188: the intake accepts the fastlane lane with a fastlane plan.
- #189: add the fastlane agent that runs the plan, then the gate and the PR.
- #190: enforce the fastlane diff limit, and send a larger job to the regular process.
- #199: Dependabot patch and minor updates with green CI take the fastlane.
- #286: stop a sync conflict of a fastlane job at `needs-human`.
