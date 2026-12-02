# Software Factory

The software factory is a Claude Code plugin with the name `factory`.
Your GitHub issues are its work queue.
Agents write a spec, build the change test-first, and review it.
The factory opens a pull request (PR) for each job.
A human approves and merges the PR.

- [Pipeline](Pipeline): how a job goes through the factory, and the queue watch.
- [Setup](Setup): how `/factory:setup` prepares a repo, and the wiki check.
- [Status](Status): the running and waiting jobs in `/factory:status`, and the factory pane with the next step for you.
- [Docs step](Docs-Step): how the factory keeps this wiki up to date.
- [Fastlane](Fastlane): the short way for a small, low-risk job, and its diff limit.
- [Design step](Design-Step): design drafts for a new user interface, `/factory:choose`, and the `factory-assets` branch.
- [PR tickets](PR-Tickets): a PR from someone else as a ticket, fork PRs, and Dependabot updates.
- [PR review](PR-Review): `/factory:review` for a PR from someone else.
- [Prober](Prober): the load and abuse test of an API job.
- [Audit](Audit): `/factory:audit`, the ASVS audit, `SECURITY.md`, and the ASVS check of each change.
- [Stacks](Stacks): the supported stacks, their gate steps, tool versions, and static analysis.
- [Config](Config): `/factory:config` and the keys of `.factory/config.json`.
- [GitHub App](GitHub-App): `/factory:setup bot`, and which login writes what.
- [GitHub log](GitHub-Log): the write queue, rate limits, and the replay of pending writes.
- [Merge integrator](Merge-Integrator): the three levels of a sync conflict in the merge, and `merge.regenerate`.
- [Release](Release): `/factory:release` and the version proposal.
- [README](https://github.com/donePM/software-factory/blob/main/README.md): install, commands, and safety notes.
- [Design](https://github.com/donePM/software-factory/blob/main/docs/design/factory-1.0.md): the full design (in German).

## Install

Install the plugin from the marketplace `donePM/software-factory`:

```
/plugin install factory --marketplace donePM/software-factory
```

Then open your project in Claude Code and run `/factory:setup`.
The README gives the steps for Claude Desktop and for updates.

## Commands

| Command | What it does |
|---|---|
| `/factory:setup` | Checks the tools, writes `.factory/config.json` and the labels, and runs a first gate check. |
| `/factory:setup bot` | Creates a GitHub App for the factory. See [GitHub App](GitHub-App). |
| `/factory:config [group]` | Guides you through the settings of `.factory/config.json`. See [Config](Config). |
| `/factory:add <todos>` | Makes issues from free text, one issue for each piece of work. |
| `/factory:plan <idea>` | Turns a product idea into ordered slices. Only "start" creates the slice issues. |
| `/factory:audit [part]` | Audits the repo, or one folder, and makes issues for the findings that you pick. See [Audit](Audit). |
| `/factory:audit security [part]` | Audits the repo against ASVS level 1 and 2, and writes the checklist into `SECURITY.md`. |
| `/factory:run [n]` | Starts the ready issues, or only issue `n`. It works from right to left on the board. A job in `approved` or `needs-human` holds new issues (`heldBy`), unless `queue.hold` is `false` in `.factory/config.json`. Without `n`, it then checks the queue every 10 minutes until you ask it to stop the watch or close the session. |
| `/factory:feedback <n> <text>` | Posts your text as a comment on the `needs-human` job `n`. Then it runs the job as `/factory:run <n>`. |
| `/factory:answer <n> <text>` | Posts your answer as a comment on the `needs-info` job `n`. Then it runs the job as `/factory:run <n>`. |
| `/factory:choose <n> <draft>` | Chooses design draft A, B, or C of the `needs-design` job `n`, and resumes it. See [Design step](Design-Step). |
| `/factory:review <pr>` | Reviews a PR from someone else. It builds, pushes, and merges nothing. See [PR review](PR-Review). |
| `/factory:status` | Shows the free slots and the ready, running, and waiting jobs. |
| `/factory:approve <n>` | Records your approval on the PR. It merges nothing. |
| `/factory:merge <n>` | Syncs the branch, runs the gate, and merges the PR. |
| `/factory:reject <n> <reason>` | Ends the `needs-human`, `approved`, or `needs-info` job `n` with your reason. It closes the PR and the issue. |
| `/factory:release` | Proposes the next version and creates a draft release. See [Release](Release). |

## Job states

Each job has one `factory:<state>` label on its issue.
For a [PR ticket](PR-Tickets), the label is on the PR.
This label is the only place for the job state.

| State | Meaning | Next states |
|---|---|---|
| (no state) | The issue is in the backlog. | `intake` |
| `intake` | The intake agent reads the issue. | `spec`, `fastlane`, `needs-info`, `rejected`, `needs-human` |
| `needs-info` | The factory waits for an answer from the author or the operator. | `intake`, `rejected` |
| `fastlane` | The fastlane agent and the gate run. See [Fastlane](Fastlane). | `approved`, `spec`, `needs-human` |
| `spec` | The designer (for a `ui-new` job) or the spec writer runs. | `build`, `needs-design`, `needs-human` |
| `needs-design` | The design drafts wait for your choice or your feedback. See [Design step](Design-Step). | `spec`, `needs-human`, `rejected` |
| `build` | The builder and the gate run. | `review`, `needs-human` |
| `review` | The reviewers run. | `build`, `approved`, `needs-human` |
| `approved` | The approver said yes. The PR waits for a human to merge. | `build`, `done`, `needs-human`, `rejected` |
| `needs-human` | The job stopped. It waits for a human. | `spec`, `build`, `done`, `needs-human`, `rejected` |
| `docs` | The documenter updates the feature pages of the wiki. | `done`, `needs-human` |
| `done` | The job is finished. | none |
| `rejected` | The intake or the operator rejected the issue. | none |

A merged PR can move a running job to `done` or `docs`.

## Project board

The board is optional. `/factory:setup` asks one time if you want it.
The board is a GitHub project with the single-select field `Factory`.
The factory moves each issue to the column of its state:

| Column | States |
|---|---|
| Backlog | no state |
| Intake | `intake` |
| Spec | `spec` |
| Design | `needs-design` |
| Build | `build`, `fastlane` |
| Review | `review` |
| Waiting | `needs-info`, `needs-human` |
| Ready to merge | `approved` |
| Docs | `docs` |
| Done | `done` |
| Rejected | `rejected` |

The board needs the `project` token scope.

## Feature pages

The wiki has one page for each feature, not one page for each issue.
Each finished job updates the pages of the features that it changes.
This page links every feature page.

## Changes
- #87: add the start page and the pipeline page.
- #146: link the feature pages, not the job pages.
- #150: Status link names the factory pane.
- #163: add `/factory:feedback` and `/factory:answer` to the commands.
- #162: add `/factory:reject` and the moves to `rejected`.
- #269: name the `queue.hold` opt-in in the `/factory:run` row.
- #270: name the queue watch in the `/factory:run` row.
- #188: the `fastlane` state is in use. Link the [Fastlane](Fastlane) page.
- #193: the `needs-design` state is in use. Add `/factory:choose`, and link the [Design step](Design-Step) page.
- #166: add `/factory:config`, and link the [Config](Config) page.
- #161: add `/factory:audit security`, and link the [Audit](Audit) page.
- #172: add `/factory:release`, and link the [Release](Release) page.
- #178: link the [Stacks](Stacks) page.
- #197: link the [Prober](Prober) page.
- #198: link the [PR tickets](PR-Tickets) page.
- #200: add `/factory:review`, and link the [PR review](PR-Review) page.
- #202: add `/factory:setup bot`, and link the [GitHub App](GitHub-App) page.
- #275: link the [GitHub log](GitHub-Log) page.
- #294: link the [Merge integrator](Merge-Integrator) page.
