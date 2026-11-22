# Wiki git calls use the gh credentials

The factory now gives its wiki git calls the credentials of `gh`. Before, git used the git config of the operator, so a wiki push could fail while setup showed green. Issue: #138.

## How to use it
1. Log in with `gh auth login` with the repo scope. You need write access to the repo.
2. Run `/factory:setup` (or `doctor`) with `docs: wiki`. The `wiki` check tells you if the wiki is ready.
3. If the check is red, do the `Fix:` line it shows. Then run setup again.

## What changed
- `WIKI_GIT` (exported from `lib/doctor.ts`) is the git prefix for every wiki call. It resets the credential helpers of the user and sets `gh auth git-credential` as the only helper. The wiki calls also set `GIT_TERMINAL_PROMPT=0`, so git never asks for a password.
- `publishWiki` (the push in `job_advance` to `done`) runs clone, status, add, commit, and push with this prefix.
- The `wiki` check in setup and `doctor` now makes two calls:
  - `ls-remote` of the wiki repo. A failure gives `the wiki repo of <repo> does not exist: <git error>`. Fix: open the wiki page and create the first page.
  - `push --dry-run` to the wiki repo. It sends no objects and creates no ref. A failure gives `git cannot push to the wiki of <repo>: <git error>`. Fix: run `gh auth status`. `gh` must be logged in with the repo scope, and you need write access to the repo.
  - If both work, the check is green: `the wiki of <repo> is ready`.
- The push check needs at least one commit in the main checkout.
- A failed wiki step now stops the job with an issue comment: `Factory stopped: the wiki <step> failed: <git error>`. `<step>` is `clone`, `status`, `add`, `commit`, or `push`. A failed clone or push adds a `Fix:` line. The job moves to `needs-human`. Run `/factory:run` without an issue number to retry.
- Without a wiki target, setup and `doctor` make no wiki git call.
- The token goes only from `gh` to git over the credential helper. It is not in argv, env, the check detail, or the comment.
