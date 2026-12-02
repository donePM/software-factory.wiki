# PR review

`/factory:review <pr>` reviews a pull request (PR) from someone else with the factory reviewers.
It posts one comment. It builds, pushes, and merges nothing.
Go back to [Home](Home).

## How to use it

Run `/factory:review <pr>`, for example `/factory:review 57`.
Only you start it. The skill takes the number only from your command.

## How it works

1. `review_start` makes a detached worktree from the head of the PR.
   It writes the job files in `.factory/reviews/<pr>/`. `job.md` has the line `- Mode: pr-review`.
2. The reviewers use the route for high risk: `routing.high` in `.factory/config.json`.
   The default is `code: sonnet` and `security: opus`.
3. The routed reviewers run in the background, one agent for each reviewer.
   The security reviewer checks the diff against ASVS, as in a job round.
4. When all review files exist, `review_post` writes one `<!-- factory:review -->` comment on the PR.
   The first line is `Factory review of PR #<n>. The factory changed nothing on the branch.`
   The verdict and the findings of each reviewer follow.
   A second run updates the same comment.
5. `review_post` removes the worktree and the folder.

## Fork PRs

When the PR comes from a fork and its author is not in `trustedBots`, the review is code-only.
The reviewers read the diff, but they run no code of the PR.

## Errors

| Error | Meaning |
|---|---|
| `not-pr` | The number is not an open PR. |
| `factory-pr` | The head branch starts with `factory/`. The factory reviews its own PRs in each round. |
| `review-kept` | An old review worktree has changes. Run the command of the `Fix:` line, then run the review again. |
| `no-review` | No review was started for this PR. Run `/factory:review <pr>` first. |
| `reviews-missing` | A routed reviewer has not written its file yet. |
| `bad-review` | A review file has a bad first line. Run the review again. |

## Limits

- The review gives no approval and no merge. It is a comment only.
- The reviewers check one state of the PR. A new push to the PR needs a new review.

## Changes
- #200: add `/factory:review` to review a PR from someone else without a build or a merge.
