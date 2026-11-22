# Wiki check skips the pre-push hook

The `wiki` check of `doctor` and `setup` now runs its dry-run push with `--no-verify`. Issue: #143.

## Why

Before, an operator with a `pre-push` hook saw the hook run during the `wiki` check. The hook could also make the check fail. Now the hook does not run for this push, so it cannot make the check red.

## What changed

- `plugins/factory/lib/doctor.ts`: the `wiki` check runs `git -C <root> push --dry-run --no-verify <wiki url> HEAD:refs/heads/factory-wiki-check`.
- `setup` with `docs: 'wiki'` uses the same check, so it runs the same argv.
- The `ls-remote` call is the same as before, with the env `GIT_TERMINAL_PROMPT=0`.
- The check messages, the `Fix:` texts, and the credentials (`WIKI_GIT`) are the same as before.
- Other pushes, such as the wiki push of `job_advance`, are the same as before.

## Notes

- A dry-run push sends no objects and creates no ref. Skipping the hook for this push is safe.
- Tests: the `DRY` constant in `plugins/factory/tests/doctor.test.ts` and `plugins/factory/tests/setup.test.ts` has the new argv.
