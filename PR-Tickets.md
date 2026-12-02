# PR tickets

A pull request (PR) from another person or a bot can be a factory ticket.
Go back to [Home](Home).

## How a PR becomes a ticket

Add the `factory` label to an open PR.
Then the queue takes the PR as a ticket, as it takes an issue.
The status labels go on the PR.
The factory opens its own PR on the branch `factory/<n>`. This PR carries only the label `factory:pr`.

## How it works

- `job_create` makes the worktree from the head of the PR, not from the base branch.
- `issue.md` has a `## Pull request` section with these lines:
  `- Author:`, `- Head:` (fork or same repo), `- Local run:`, and `- CI:`.
  A `## Pull request diff` section quotes the diff, at most 2000 lines.
- The intake reads the author, the CI status, and the diff.
- After the job, `closeTicket` closes the PR ticket:
  - At `done`, it first comments `The factory merged this change through PR #<m>.`, with the factory PR.
  - At `rejected`, it closes the PR without that comment.

## Fork PRs

The factory runs the code of a fork PR on your machine only when its author is a trusted bot.

| Key in `.factory/config.json` | Default | Meaning |
|---|---|---|
| `trustedBots` | `["dependabot[bot]", "renovate[bot]"]` | The authors of fork PRs whose code the factory runs. |

A fork PR from another author stops with the error `fork-pr` and goes to `needs-human`.
Review such a PR by hand, or add its author to `trustedBots`. Then move the job on.

## Dependabot updates

The factory reads the update type from the PR title, for example `bump x from 1.2.3 to 1.2.4`.
`issue.md` then has a line `- Update: patch (dependabot)`, `minor`, `major`, or `unknown`.
Before version 1.0.0, a change of the second number counts as `major`.

A Dependabot PR takes the [fastlane](Fastlane) when all of these are true:
- The author is `dependabot[bot]`.
- The CI status is `success`.
- The update is `patch` or `minor`.

A major update takes the regular process.
For such a fastlane job, the diff limit counts only the commits after the head of the Dependabot PR.

Set this in `.github/dependabot.yml`, so that the commits follow Conventional Commits:

```yaml
commit-message:
  prefix: chore
  include: scope
```

## Limits

- The update type comes only from the title. A group update has the type `unknown` and takes the regular process.
- The diff in `issue.md` is cut after 2000 lines.

## Changes
- #198: run a PR from someone else with the `factory` label as a ticket.
- #199: Dependabot patch and minor updates with green CI take the fastlane.
- #288: close a PR ticket after the merge of its factory PR.
