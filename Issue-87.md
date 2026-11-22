# Wiki start page and pipeline page of the factory

The factory wiki now has a start page (`Home`) and a pipeline page (`Pipeline`). The repo keeps their sources in `docs/wiki/`. The docs step pushes them to the wiki together with each job page. Issue: #87.

## How to use it
1. Edit or add a page file in `docs/wiki/` and merge it through a normal job.
2. When a docs job reaches `done`, `job_advance` copies the pages to the wiki and pushes once.
3. Read `Home` for what the factory is, how to install it, the six commands, the job states, and the project board.
4. Read `Pipeline` for the agents, the rounds, the gate, the reviews, the human approval (and `merge.auto`), the merge, and the docs step.

The pages reach the wiki with the first docs job that runs on a factory release that has this change.

## What changed
- `job_advance` with `to: done` copies each file in `<worktree>/docs/wiki/` to the root of the wiki clone. The file name must match `^[A-Za-z0-9][A-Za-z0-9-]*\.md$`.
- Other names are skipped, for example `../x.md`, `_Sidebar.md`, and `notes.txt`.
- A missing `docs/wiki/` folder is not an error. Then only `Issue-<n>.md` is published.
- `Issue-<n>.md` is written after the repo pages. The job page wins on a name clash.
- The repo pages and the job page go into one commit and one push.
- A failed clone or push still moves the job to `needs-human`.
- A page that you remove from `docs/wiki/` stays in the wiki. Remove it by hand.
- New files: `docs/wiki/Home.md` and `docs/wiki/Pipeline.md`.
- `CLAUDE.md` says that the docs step also pushes the pages in `docs/wiki/`.
- Two new tests in `plugins/factory/tests/job-advance.test.ts` cover the page copy, the skipped names, and the missing folder.
