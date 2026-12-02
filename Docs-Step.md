# Docs step

The docs step keeps this wiki up to date after each merge.
Go back to [Home](Home).

## When it runs

Set `docs.target` to `wiki` in `.factory/config.json`.
Then the merge sets the job to `docs`, not `done`.
The merge closes the issue. The job still counts as running, and it takes a slot.

## Feature pages

The wiki has one page for each feature of the project.
`Home.md` is the index. It links every feature page.
A page describes the feature as it works now, not the issue.
Each feature page ends with a `## Changes` list with the issue numbers.

## How it works

1. `job_sync` clones the wiki into `<jobDir>/wiki`.
   The clone uses the gh login and never asks for a password.
2. The `documenter` agent reads the wiki pages and the merged diff.
3. It writes `docs.md`. The file has one `## Page <Name>.md` section for each changed page.
   It updates the feature pages that the change touches.
   It creates a page only when no page fits.
4. `job_advance` with `to: done` makes a new clone of the wiki.
   The clone is `<jobDir>/wiki-push`, with `--depth 1`. A change in `<jobDir>/wiki` never reaches it.
   It writes the pages to that clone, not to the clone of the documenter.
   It runs `git rm` for each `Issue-<digits>.md` file.
   It pushes all changes in one commit `docs(wiki): document #<n>`.
   With no change in the clone, it makes no commit and no push.
5. The factory posts a `<!-- factory:docs -->` comment on the issue.
   The first line is `Docs:` and the links of the changed pages.
   The full `docs.md` text follows.
6. The factory sets `done` and cleans up.

A page name uses only letters, digits, and `-`, and ends in `.md`.
The factory refuses other names and the names `Issue-<n>.md` with the error `docs-bad-page`.
It refuses `docs.md` with the error `docs-not-done` when the status is not `DONE`, when there is no page, or when a page is empty.
Both errors come before any wiki git call.
A failed clone in `job_sync` stops with the error `wiki-clone` and a `Fix:` line.

## Resume a closed docs issue

The merge closes the issue before the docs step runs.
`/factory:run <n>` accepts this closed issue when it has the `factory:docs` label.
`queue` lists the job under `running`, adds no label, and the documenter starts.
`/factory:run <n>` still refuses other closed issues (no status label, `done`, or `rejected`) with `#<n> is closed`.
It also refuses a PR, and an open issue in `done` or `rejected`.

## Rules for the documenter

The documenter writes `docs.md` only with the `Write` tool, never through Bash.
A redirect, `tee`, `cat <<EOF`, and a script are not allowed.
It uses Bash only to read:
- `git -C <worktree> diff`, `git -C <worktree> log`, and `git -C <worktree> rev-parse`.
- Read commands in `<jobDir>/wiki`.

When a hook blocks a command, the documenter does not run it again with other words.
It does not run another command that does the same thing.
When the hook blocks the required diff step, it writes `STATUS: BLOCKED`.
These rules are prompt text. The hooks are the real control.

## Credentials

All wiki git calls get the credentials from gh.
An empty credential helper drops the helpers of the user first.
Git never prompts for a user name.

## Rebuild on another machine

The docs comment holds the full `docs.md` text.
When the job folder is missing, `job_sync` writes `docs.md` from this comment.
A docs job gets a new worktree from the base branch, because its PR is merged.
The pipeline then finishes the job without a new documenter run.
A comment with only the link line is not enough. Then the documenter runs again.

## A failed wiki step

A failed wiki git step sets `needs-human`. The merge stays.
The stop comment names the failed step, for example `clone` or `push`.
A failed clone or push adds a `Fix:` line.
`/factory:status` shows the closed job with the next step.
Fix the cause. Then run `/factory:run` without an issue number.
The sweep sets `docs` again, and the documenter runs again.

## Pages that changed after the clone

`job_sync` also writes `<jobDir>/wiki.tree`. This file is the output of `git ls-tree HEAD` in the clone.
Before the push, `job_advance` with `to: done` compares each page of `docs.md` with the remote wiki.
When another job pushed one of these pages after the clone, the factory pushes nothing.
It deletes `docs.md` and returns the state `docs` with a `stale` list of the pages.
Then the pipeline calls `job_sync` for a new clone and starts the documenter again.
So a docs step never overwrites the pages of another job.

## Limits

- The documenter cannot delete or rename a feature page. Only the `Issue-<digits>.md` pages are deleted.
- `_Sidebar.md` is not supported.
- The `docs/wiki/` folder of the repo is not copied to the wiki.

## Changes
- #133: rebuild `docs.md` from the docs comment.
- #137: show the retry step after a failed wiki push.
- #138: give the wiki git calls the gh credentials.
- #146: keep one page for each feature, and delete the `Issue-<n>` pages.
- #251: let `/factory:run <n>` resume a closed issue in `docs`.
- #246: the documenter writes `docs.md` only with `Write`, and reads with Bash only.
- #284: never overwrite wiki pages that another job pushed after the clone.
