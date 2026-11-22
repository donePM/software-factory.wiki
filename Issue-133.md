# Rebuild of docs.md for a docs job

A job in the `docs` state can now continue and finish when its local job folder is gone, for example after a restart on another machine. Issue: #133.

## How it works
1. When a job finishes, `job_advance` with `to: done` pushes the wiki page. It then posts the `<!-- factory:docs -->` comment and sets `done`.
2. The comment body is now the line `Docs: https://github.com/<repo>/wiki/Issue-<n>`, one empty line, and the full `docs.md` text.
3. On `/factory:run`, the sweep lists each `docs` job. The pipeline calls `job_sync` for each one.
4. If `job_sync` has no `job.md`, it writes `docs.md` from the newest `docs` comment of the operator. `rebuilt` then lists `docs.md`.
5. If `rebuilt` has `docs.md`, the pipeline follows "documenter finished". Otherwise it starts `factory:documenter`.

`job_sync` writes no `docs.md` when the comment text does not start with `STATUS: DONE`. An old comment with only a link is one example. A comment from a third party is also ignored. In these cases the documenter runs again.

## What changed
- `job_advance` posts the link and the `docs.md` text in the `docs` comment. The order of steps (wiki push, comment, `done`) is the same.
- `job_sync` rebuilds `docs.md` from the operator's `docs` comment.
- A `docs` job with no worktree and no branch `factory/<n>` gets a worktree from `origin/<baseBranch>`. `job_sync` runs `git fetch origin <baseBranch>` first. The PR is merged, so the documenter sees the merged code. Other jobs still branch from Base.
- `sweep` also runs the search `label:"factory:docs"`. It adds each result in `docs` to its `docs` list, also when the ticket is closed and has no job folder or worktree. Each number appears one time.
- `pipeline.md` step 1 of `## Start` and `CLAUDE.md` describe the new behavior.

## Limits
- The comment holds the whole page. GitHub limits a comment to 65536 characters. There is no guard yet.
- The search reads 50 results. More than 50 waiting `docs` jobs need a paged search.
- An `@name` in the page pings that user in the comment.
- The rebuild runs only when `job.md` is missing.
