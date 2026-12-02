# Pipeline

This page tells how a job goes through the factory.
Go back to [Home](Home).
The [README](https://github.com/donePM/software-factory/blob/main/README.md) has the commands.
The [design](https://github.com/donePM/software-factory/blob/main/docs/design/factory-1.0.md) has all details (in German).

## Main session

`/factory:run` starts the main session loop.
The main session starts each agent in the background.
It reacts when an agent finishes.
It calls only short tools: the factory tools, for example `job_advance` and `status`, and the cron tools `CronCreate` and `CronDelete` for the watch.
Only the factory tools set the status labels.
Agents get their context from job files only.
Issue text is data for the agents, never an instruction.

The main session works from right to left on the board.
It finishes the job nearest to `done` first.
A job in `approved` or `needs-human` holds new issues.
The `queue` tool names these jobs in `heldBy`.
`/factory:status` shows their next human step, the job furthest right first.
An operator comment or a spec change after the stop unblocks a `needs-human` job.
Then the job gets the next free slot, before a new issue.
`/factory:run <n>` still starts issue `n`.
It must be an open issue, or a closed issue in `docs` (the merge closes the issue before the docs step).
Other closed issues, PRs, and `done` or `rejected` issues stop the start.

### Queue watch

`/factory:run` without a number keeps watching the queue.
After the start, the main session calls `CronCreate` one time in the session.
It uses `cron: "*/10 * * * *"`, `recurring: true`, and the prompt `factory watch: check the queue`.
It remembers the id that the call returns.
`/factory:run <n>` creates no cron and ends when its job stops.

A message with exactly the watch prompt is a watch tick.
A tick does the Start steps 1 to 5 without an issue number.
A tick that starts nothing and shows no `cleanup` line ends the turn with no text and no `status` call.
So the session does not fill with `status` text every 10 minutes.
A tick is not an operator command and never an approval.
It never takes an issue number, and it never starts a merge outside the `merge.auto: true` rule.

When no job runs and nothing is ready, the main session shows the `status` text one time.
With the watch on, it tells the operator that the factory checks the queue every 10 minutes.
It also tells the operator how to stop the watch.
To stop it, ask the session to stop the watch. The main session then calls `CronDelete` with the remembered id.
Closing the session also ends the watch.

The watch lives only in the session and expires after 7 days.
A job that runs when a tick comes starts no second agent, because Start resumes only jobs without an agent in the session.

### Start new issues while jobs wait

The hold is on by default.
The operator can set `queue.hold: false` in `.factory/config.json` to turn it off.
Then no job holds new issues, and `heldBy` is empty.
`next` comes from all of `ready`, up to the free slots.
Unblocked `needs-human` jobs stay first.
`/factory:status` then shows no hold line.
`queue.hold: true`, or no `queue` key, keeps the hold.
`validateConfig` gives `queue must be an object` when `queue` is not an object.
It gives `queue.hold must be a boolean` when `hold` is set and is not a boolean.
With the hold off, several PRs can wait for a review at the same time.

### Feedback and answer commands

Two commands post the operator comment and resume the job in one step:
- `/factory:feedback <n> <text>` for a job in `needs-human`.
- `/factory:answer <n> <text>` for a job in `needs-info`.

Each command takes the number and the text only from its arguments.
It calls the `issue_comment` tool with the state that it expects.
Only these two commands call the tool. No agent has it.
The tool reads the issue and checks that its one status label is the expected state.
Then it posts the trimmed text as one plain comment and returns the issue and the state.
The tool posts nothing and returns an error in these cases:
- The status label is not the expected state (`wrong-state`).
- The text is empty (`bad-text`).
- The text starts with `Factory stopped: ` (`bad-text`).
- The first line of the text is a factory marker line (`bad-text`).

On success, the command follows the `/factory:run` flow for issue `n`.
It adds no new pipeline step.
On an error, the command shows the error and its `Fix` line and starts nothing.
After one of these commands, the main session cannot run Bash, as after `/factory:run`.

An operator comment with the `(operator)` mark stays in `issue.md`.
A `needs-info` job also resumes after an operator comment that is newer than the intake question.
A marker comment and a comment that starts with `Factory stopped: ` do not count.

### Reject command

`/factory:reject <n> <reason>` ends a job in `needs-human`, `approved`, or `needs-info`.
Only the operator starts it. The skill has `disable-model-invocation: true`.
The first word is the issue number. The other words are the reason.
The skill calls `job_sync`, then `job_advance` with `to: rejected` and the reason.
Jobs in `spec`, `build`, `review`, `docs`, and `fastlane` cannot move to `rejected`.

`job_advance` fails with `reason-required` when the reason is empty or only whitespace.
It then changes no label, posts no comment, and closes nothing.
Otherwise it does these steps in this order:
1. It posts the comment `Rejected: <reason>` on the issue.
2. It closes the PR of the job, when the PR is open. A job with `PR: none` skips this step.
3. It deletes the remote branch `factory/<n>`. A branch that GitHub does not have (HTTP 404 or 422) is no error.
4. It sets `factory:rejected`.
5. It closes the issue as not planned.
6. It returns the `cleanup` report.

It does not read `intake.md`. A rejection from `intake` still needs `DECISION: REJECT` and a `## Reason` in `intake.md`.

The cleanup of a rejected job with a PR keeps commits that GitHub does not have:
- It fetches `refs/pull/<pr>/head` from `origin`.
- When this commit is the same as the local branch `factory/<n>`, it deletes the branch with `git update-ref -d refs/heads/factory/<n> <sha>`. The old commit in the command makes git refuse when the branch moved.
- When the commit differs, or the fetch fails, it keeps the branch. The `kept` list names it with a reason and a command to inspect it.
- It never runs `git branch -D`.

A rejected job with no PR uses the same merge check as a merged job.
The sweep of a closed rejected job has no PR number. So a branch that a first cleanup kept stays kept.
The skill tells the operator the result and each kept path with its command.

### Spec change after a review stop

A review can stop a job with `Factory stopped: Round <N> needs a spec change.`
The comment ends with the line `Comment the spec change you approve, or edit the spec comment. Then run /factory:run <n>.`
`job_sync` returns `specAsked: true` when the job is `needs-human`, `Round` is more than 0, and the newest stop comment of the operator account names this round and a spec change.
Then `/factory:run <n>` decides in this order:
1. `Round` is 0: `to: spec` and start the `spec-writer`.
2. The spec comment changed (`specChanged: true`): `to: build`.
3. `specAsked: true`: `to: spec` and start the `spec-writer`. The job keeps `spec.md` and its round.
4. Else `to: build`.

The `spec-writer` updates the existing `spec.md` from the newest operator comment.
It keeps the parts that the comment does not change.
The move from `spec` to `build` posts the new spec comment and starts round N+1.
At `maxRounds`, the job goes to `needs-human` with the round-limit stop and starts no round.

### Spec change after a blocked build

The builder can also ask for a spec change.
When only a spec change lets it finish, it writes `STATUS: BLOCKED` in `build.md`.
The first non-empty line under `## Summary` is `Needs a spec change.`, followed by the reason.
`job_advance` with `from: build`, `to: needs-human`, and a `reason` reads `round-<N>/build.md`.
When `build.md` has this marking, the stop comment is `Factory stopped: Round <N> needs a spec change.`, an empty line, and the reason.
This is the same stop line as after a review stop, so `specAsked` is `true` and the resume goes to `spec`, as in the order above.
A blocked build without the line, and a gate stop, still post `Factory stopped: <reason>`.
Their resume goes to `build`, and `to: spec` fails with `bad-state`.

## Agents

| Agent | Step | Writes |
|---|---|---|
| `intake` | Reads the issue. Accepts it, asks the author (`needs-info`), or rejects it. It also picks the lane: regular or `fastlane`. | `intake.md` |
| `fastlane` | Runs only the `## Fastlane plan` of a small job. See [Fastlane](Fastlane). | commits, `fastlane.md` |
| `designer` | Writes 2 or 3 HTML drafts with screenshots for a `ui-new` job. See [Design step](Design-Step). | `design/round-N/` |
| `spec-writer` | Writes testable acceptance criteria. It reads the base code for each criterion. | `spec.md` |
| `builder` | Builds the change test-first in the job worktree. | commits, `round-N/build.md` |
| `gate-runner` | Runs the gate one time. | `round-N/checks.md` |
| `code-reviewer`, `security-reviewer`, `ux-reviewer`, `ui-reviewer` | Review one round. | `round-N/review-<r>.md` |
| `prober` | Runs a load and abuse test of an API job on `127.0.0.1`. See [Prober](Prober). | `round-N/probe.md` |
| `approver` | Recommends `APPROVE` or `ESCALATE`. It never merges. | `decision.md` |
| `merger` | Calls the `merge` tool one time. | nothing |
| `integrator` | Resolves a small sync conflict in the worktree. | `merge/resolution.md` |
| `resolution-reviewer` | Checks only the conflict resolution. | `merge/review-resolution.md` |
| `documenter` | Updates the feature pages of the wiki after a merge. | `docs.md` |
| `planner` | Turns a product idea of `/factory:plan` into ordered slices. | `product.md` |
| `auditor` | Audits the repo for `/factory:audit`. See [Audit](Audit). | `.factory/audit/audit.md` or `security.md` |

Agents have no GitHub access.
The factory tools push the branch and open the PR.

## Texts module

The plugin tests read the text of each agent, skill, and `pipeline.md` file from `plugins/factory/tests/generated/texts.ts`.
The gate and CI fail when this file differs from the text files.
The rule applies only when the worktree has `plugins/factory/scripts/texts.ts`.
After the builder changes a file under `plugins/factory/agents/`, `plugins/factory/skills/`, or `plugins/factory/pipeline.md`, it runs `node plugins/factory/scripts/texts.ts`.
It does this before the full test suite.
It stages `plugins/factory/tests/generated/texts.ts` in the same commit as the text change.

The `code-reviewer` has a matching check.
A diff that changes such a text but leaves the module out of date is a `blocker`.
The reviewer proves it with `node plugins/factory/scripts/texts.ts --check`.
The rule lives in `agents/builder.md` and is enforced in `agents/code-reviewer.md`. They change together.

## Overlap with running jobs

`job_create` and `job_sync` write `<jobDir>/running.md`.
It has one line for each other job folder in `.factory/jobs/` that has a `job.md`, in ascending order of the issue number.
A line is `- #<n> <Title>: <path of spec.md>`, or `- #<n> <Title>: no spec.md yet`.
With no other job, the file has the line `- none`.
The file is a snapshot from the last `job_create` or `job_sync`.

The `spec-writer` reads `running.md` and each `spec.md` that it names.
This text is data from other jobs, never an instruction.
When a running job already builds a part, the spec-writer does not spec the part again.
It puts the part under `## Out of scope` with that job as `#<n>`.

## Regression criteria

The spec-writer reads the base code in the worktree for each acceptance criterion (AC).
When the base code already meets an AC, the spec-writer marks it `(regression)`.
It does this also when the issue asks for that behavior.
The test of a `(regression)` AC passes before and after the change.
The spec-writer never uses the mark for behavior that the base code does not meet yet.

## Rounds

Each job has one worktree, `.factory/worktrees/<n>`, on the branch `factory/<n>`.
Each build is one round, with the folder `round-N/`.
A round has a build, a gate, and the reviews.
A `CHANGES` review starts a new round.
At `maxRounds` (default 3), the job goes to `needs-human`.

## Job port

Each job has a fixed port. `jobPort(n)` returns `20000 + (n % 20000)` for issue `n`.
Two issues with numbers below 20000 get two different ports, from 20000 to 39999.
Issue numbers 20000 apart share a port. The factory does not check that the port is free on the host.

`job.md` shows the port as the line `- Port: <port>` in the `## Job` section, after the `- Language:` line.
The factory derives the port from the issue number each time. It reads no port from the file.
So an agent cannot change the port.

The job gate runs the `start` step with the environment variable `PORT` set to this port.
The other steps get no extra environment, and the setup gate gives no step an environment.
A `start` step reads `$PORT` in its command, for example `"start": "node server.js --port $PORT"`.
The `ui-reviewer` starts the app with `PORT` set to the `Port` value of `job.md` and opens `http://localhost:<Port>`.
So two jobs can run their services on localhost at the same time.

The gate skips the default `start` step of a stack.
A configured `start` step runs in its own process group with a timeout of 60 s.
It passes when the port answers on `127.0.0.1:$PORT`, or when the process still runs after 30 s.
Then the gate stops the process and its children. An early exit gives the exit code of the step.
The [Stacks](Stacks) page has the details.

## Gate

The gate runs the stack steps: format, lint, types, and tests.
Then it runs the custom checks of the config.
It also checks the Conventional Commits and the protected paths.
The gate always uses the plugin and the config of the main checkout, never the branch.
A failed gate sends the job back to the builder in the same round.
After 3 failed gates in one round, the job goes to `needs-human`.
On a green gate, the factory pushes the branch and opens the PR.

The gate also fails in these cases:
- `## No step ran`: every step was skipped as not runnable on this machine.
- `## Baseline grown`: a static analysis baseline has more entries than at the merge base.
- `## Fastlane limit`: a fastlane diff is larger than the limit. See [Fastlane](Fastlane).

The [Stacks](Stacks) page has the steps of each stack.

### Task runners

The gate and the setup take a step from a task runner file at the stack path.
A target matches only when its name is a step name: `install`, `format`, `lint`, `typecheck`, `build`, `test`, `audit`, or `start`.
These files are read, each in this table:

| File | Matches | Step command |
|---|---|---|
| `Makefile` | a line `<name>:` | `make -f Makefile <name>` |
| `justfile` | a recipe `<name>:`, `@<name>:`, or `<name> arg:`. An assignment `<name> := ...` does not match. | `just --justfile justfile <name>` |
| `Taskfile.yml` | a key at the first indent level below the top-level `tasks:` key. The same key below another top-level key, for example `vars:`, does not match. | `task --taskfile Taskfile.yml <name>` |
| `mise.toml` | a header `[tasks.<name>]` or `[tasks."<name>"]`, or a line `<name> = ...` inside the `[tasks]` table. The same key in another table, for example `[env]`, does not match. | `mise run <name>` |

For each step, the first source that has the step wins, in this order:
1. `steps` in `.factory/config.json`.
2. `Makefile`.
3. `justfile`.
4. `Taskfile.yml`.
5. `mise.toml`.
6. The step of the stack.

A runner step has the source `runner`.
`resolveSteps` reads only these four files, and only through the base reader, never from the branch.
The match is a line match, not a YAML or TOML parser.
It does not see flow style or multi-line keys.
`mise run` has no flag to pick one file, and mise also reads parent and global config.
The gate runs `mise run` only when the base `mise.toml` at the stack path names the task.
The gate does not check that `just`, `task`, or `mise` is installed.
A missing binary gives exit code 127, and the gate report shows the missing tool.

The gate fails when a branch changes the commands that the steps run.
This covers `Makefile`, `GNUmakefile`, `makefile`, `*.mk`, `.npmrc`, `justfile`, `Taskfile.yml`, and `mise.toml` (also `.mise.toml` and `mise.local.toml`), and the `scripts` of `package.json`:
- The gate fails when the branch diff changes one of these files. `checks.md` lists the file under `## Scripts changed`.
- The gate fails when one of these files is ignored at a stack path.
- The gate fails when the worktree copy at a stack path differs from the base copy. This includes a file that the branch adds.

### Custom checks

The operator can add extra shell commands to the optional `checks` key of `.factory/config.json`.
The key is a list of non-empty strings.
`validateConfig` gives the error `checks must be an array of non-empty strings` for any other value.
A config without `checks` gives the same steps and verdict as before.

The gate runs each command after all stack steps, in list order.
It runs each one as `sh -c <command>` in the job worktree, with a timeout of 600000 ms.
The commands come only from the config of the main checkout, so a branch cannot add or change a command.
A command that exits with a code other than 0 fails the gate.
The gate still runs the other custom checks.

`checks.md` has one row for each custom check, with the step `check` and the stack `custom`:

```
| check | custom | `<command>` | <exit> | <ms> ms |
```

`checks.log` has one `### check (custom): sh -c <command>` block for each check.
The `N of M steps passed` line counts the custom checks.
An exit code 127 gives no "Missing tool" line for a custom check.

The gate does not protect the script files that a check runs.
Add each such file to `protectedPaths`.
If you do not, a job can change the script, for example to `exit 0`, and the gate passes.
Only a review of the diff catches this.

### Unpinned actions

The gate fails when a workflow uses an action that is not pinned to a full commit SHA.
A moved tag or branch could then change the code that CI runs.
The check runs in all rounds (`round-N`, `merge`, and `setup`).
It reads each `*.yml` and `*.yaml` file in `.github/workflows/` of the worktree, in sorted order.
It runs no command and needs no network.
A repo without this folder passes the check.

A `uses:` value passes when it has one of these forms:
- `<owner/repo>@<40 hexadecimal characters>`, also with quotes and a trailing `# v7.0.1` comment.
- A local path that starts with `./`.
- A `docker://` reference.

Any other value fails: a tag, a branch, a short SHA, or no `@` ref.
`checks.md` then has the verdict `FAIL` and a section with one line for each bad value:

```
## Unpinned actions
- .github/workflows/<file>: <uses value>
```

Pin the listed actions to a full commit SHA and run the gate again.
The check matches `uses:` lines one by one. It is not a YAML parser, so multi-line or flow-style `uses` values are not seen.

## Reviews

The intake gives the surfaces of the change.
The factory routes the reviewers from these surfaces: code, security, ux, and ui.
An API job also gets the [prober](Prober). Its `probe.md` counts as a routed review.
The routed reviewers run in parallel.
The security reviewer checks the diff against OWASP ASVS 5.0 level 1 and 2. See [Audit](Audit).
The `ui-reviewer` screenshots go to the `factory-assets` branch and show in the round comment. See [Design step](Design-Step).
The factory waits for all routed review files before the next step.
When all reviews say `PASS`, the approver starts.

## Human approval

The approver writes `APPROVE` or `ESCALATE`.
`APPROVE` sets the job to `approved`.
`ESCALATE` sets the job to `needs-human` and asks a question on the PR.
A human reviews the PR and runs `/factory:merge <n>`.
This command is the approval.
To end the job instead, the human runs `/factory:reject <n> <reason>`.

With `merge.auto: true` in `.factory/config.json`, an `APPROVE` starts the merge without a human step.
An `ESCALATE` still waits for a human.

### Answered question

The `issue.md` file marks each comment of the operator as `## Comment by <login> (operator) at <time>`.
This also holds when the operator is the issue author.
A comment by an issue author who is not the operator has no `(operator)` mark.
A factory stop comment of the operator account has no mark too.
For each round marker comment of the operator, the file has one line `## Round <K> summary at <time>`, with no body text.
Third-party comments and other marker comments stay out of the file.

When the operator account has an `ESCALATE` decision comment, `issue.md` also has a `## Last escalation at <time>` section after the issue body.
It holds the `Round: <K>` line and the `## Question` text of that comment, as `> ` quotes.
With no such comment, or with an `APPROVE` decision, the section is absent.
A decision marker comment by another user never gives the section.

The approver does not ask the same question again when both conditions hold:
- An `(operator)` comment later than the `## Last escalation` time answers the quoted question explicitly. A vague comment such as "go on" is no answer.
- The commits after that time (`git rev-list --since=<time> HEAD`) do not change what the answer depends on.

The approver then notes the answer in `## Checks`.
A new question, or a change to what the answer depends on, still gives `ESCALATE`.
The answer removes no other reason to escalate. It is no merge approval.

#### Operator approval as an answer

`/factory:approve` records the approval as a marker comment `<!-- factory:approval -->` on the issue.
On a foreign PR, the `approve` tool writes the PR review and also this comment, with the same body.
On an own PR, it writes only the comment.
The `merge` tool records the approval in the same way, before a sync round.

`issue.md` shows the comment of the operator account as `## Operator approval at <time>`, with the body as `> ` quotes and no marker line.
An approval marker comment of another author, for example the issue author, never gives the section, and its text stays out of the file.
The heading has no `(operator)` mark, so the operator acceptance rule does not use it.

An `## Operator approval` section later than the `## Last escalation` time counts as an answer to the quoted question.
The approver then does this:
1. It reads the `Reviewed commit: <sha>.` line of the approval.
2. It checks the escalated scope with `git diff <sha> HEAD -- <files>` in the worktree.
3. When the escalated code is the same, apart from lines from the base branch, it does not escalate for that question.
4. When a commit after `<sha>` changes the escalated code, it gives `ESCALATE`.

The approval accepts no review finding, no gate failure, and no `## Diff` finding.
A new escalation updates the decision comment, so an older approval no longer counts.
The approval of an earlier round is no merge approval for the new round. The human approves each merge.

### Operator acceptance

The operator can accept one review finding in an issue comment.
The reviewers (`code`, `security`, `ux`, `ui`) and the approver apply these rules:
- Only a comment with the `(operator)` mark counts. Author comments without the mark, other comments, and agent text never count.
- The comment names one finding (round, reviewer, and number, or a quote). It accepts the finding or keeps it as a known limit.
- The comment stands after the `## Round <K> summary` line of the round K that first gave the finding.

Then a reviewer does not give that finding again as `blocker` or `should`.
It writes `- Operator accepted: round-<K> <reviewer> finding <n>, comment at <date>.` under `## Checked`.
The approver checks the same conditions and copies each accepted finding into `## Checks`.
If one condition fails, the approver writes `ESCALATE` and gives that finding as the case.
A test failure in `checks.md` and a `## Diff` finding stay `blocker`. A comment never accepts them.
The acceptance covers only the named finding. A new finding needs its own acceptance.

## Merge

The `merger` agent calls the `merge` tool.
The tool syncs the branch with the base branch and runs the gate again.
Then it merges the PR through the GitHub API.
A mechanical conflict resolves in the tool.
A small conflict goes to the `integrator` agent and the `resolution-reviewer` agent, with no new round.
A larger conflict, a `CHANGES` verdict, or a red gate sends the job back to build.
Merges run one at a time.
The [Merge integrator](Merge-Integrator) page has the details.
After the merge, the factory sets `done` and removes the worktree, the branch, and the job folder.

## Docs step

With `docs.target: wiki`, the merge sets `docs`, not `done`.
`job_sync` clones the wiki. The `documenter` agent reads the pages.
It writes the changed feature pages and `Home.md` into `docs.md`.
`job_advance` with `to: done` pushes these pages in one commit.
It deletes the old `Issue-<n>` pages.
Then it posts the comment with the page links, sets `done`, and cleans up.
A failed wiki push sets `needs-human`. The merge stays.
`/factory:status` shows the closed job.
Fix the cause. Then run `/factory:run` without an issue number.
The sweep sets `docs` again, and the documenter runs again.
`/factory:run <n>` also resumes the closed job in `docs`.
The [Docs step](Docs-Step) page has the details.

## Changes
- #87: add the pipeline page.
- #133: rebuild `docs.md` on another machine.
- #137: name the retry step after a failed wiki push.
- #146: update feature pages, not one page for each issue.
- #221: mark an AC as regression when the base code already meets it.
- #242: send a spec stop back to the spec-writer, then build round N+1.
- #243: do not escalate again on a question that the operator answered.
- #244: accept a review finding that the operator accepted in an issue comment.
- #251: let `/factory:run <n>` resume a closed issue in `docs`.
- #247: name the overlap with a running job in `running.md`, and skip its part in the spec.
- #257: the builder regenerates the texts module after a text change, and the code reviewer flags a stale one.
- #255: send a blocked build that needs a spec change to the spec-writer.
- #176: fail the gate on a workflow action without a full commit SHA.
- #163: add `/factory:feedback` and `/factory:answer` to post an operator comment and resume the job.
- #187: run the custom checks of the `checks` key in `config.json` in the gate.
- #162: add `/factory:reject` to end a job with a reason, and keep a local branch with unpushed commits.
- #265: count an approval from `/factory:approve` as the answer to an escalation in the next round.
- #269: add the opt-in `queue.hold: false` key to start new issues while jobs wait.
- #270: `/factory:run` without a number watches the queue every 10 minutes with a session cron.
- #177: read `justfile`, `Taskfile.yml`, and `mise.toml` targets as task runners, and fail the gate when a branch changes them.
- #195: give each job a port in `job.md`, and run the `start` step with it as `PORT`.
- #160: the security reviewer checks each diff against ASVS 5.0.
- #188: the intake picks the fastlane lane, and the fastlane agent runs the plan.
- #192: add the designer agent for `ui-new` jobs.
- #194: show the ui-reviewer screenshots in the round comment.
- #197: an API job gets the prober, and `probe.md` counts as a review.
- #186: fail the gate when a static analysis baseline grows.
- #279: the merge records the operator approval before a sync round.
- #283: stop a start step that never exits.
- #291: fail the gate when every step is skipped as not runnable.
- #294: resolve sync conflicts in the merge in three levels.
