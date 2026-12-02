# Merge integrator

The merge syncs the job branch with the base branch before the gate.
A conflict can stop this sync.
The factory resolves a conflict in one of three levels.
Go back to [Home](Home), or see the [Pipeline](Pipeline) page for the merge step.

## The three levels

| Level | Conflict | Who resolves it | Result |
|---|---|---|---|
| Mechanical | A file in `merge.regenerate`, or hunks where both sides only add lines. | The `merge` tool. | The tool commits the merge and goes on. No review runs. |
| Small | At most 3 files and 60 conflict lines. | The `integrator` agent. The `resolution-reviewer` agent checks the result. | The merge goes on. No new round runs. The human approval stays valid. |
| Larger | More than 3 files or 60 lines, or a conflict that the tool cannot read. | The `builder` agent, in a new round. | The job goes back to build, as before. |

The limits of the small level are fixed in the code.
The tool undoes the merge for each conflict that it does not resolve itself.

### Mechanical

- A file in `merge.regenerate` is written again with its command.
  The command runs after the other files are resolved, because it can read them.
- In a text file, a hunk where both sides only add lines keeps both sides, the branch side first.
- A file that one side deleted, or that both sides added, is not mechanical. It goes to a higher level.
- A failed command undoes the merge. The conflict then goes to a higher level.
- The tool posts a comment with the resolved files.

### Small

1. The `merge` tool undoes the merge.
   It writes `<jobDir>/merge/conflict.md` with the head commit, the base commit, and the conflicting files.
   It stops with the error `sync-resolve`. The job state does not change.
2. The `integrator` agent merges the base commit in the worktree.
   It changes only the conflict hunks, and runs a generated file's command last.
   It commits with the message `chore(factory): sync with <base>`.
   It writes `merge/resolution.md` with `STATUS: DONE` and the `Commit:` line, or with `STATUS: BLOCKED`.
3. The `resolution-reviewer` agent checks only the resolution.
   It reads `git show --remerge-diff <commit>`. This diff shows only what the commit changed against the automatic merge.
   It writes `merge/review-resolution.md` with `VERDICT: PASS` or `VERDICT: CHANGES`.
4. The `merger` runs again with the same approval.
   The merge tool accepts the resolution commit only when the review passed for that commit.
   Then the gate runs, and the PR merges.

The `/factory:merge` call is the approval.
You do not run it again after a `sync-resolve` error.

### Larger, or a failed resolution

The job goes back to build in a new round, and the builder merges the base branch.
This happens in these cases:

- The conflict is larger than the small limits.
- The integrator writes `STATUS: BLOCKED`.
- The review gives `CHANGES`, or a file is missing.
- The gate is red on the resolution.

The tool then resets the branch to the commit before the resolution.
A fastlane job has no build round. It becomes `needs-human`.

## The `merge.regenerate` key

The key maps a generated file to the shell command that writes it.
The command runs in the worktree.
Set it with `/factory:config`, or in `.factory/config.json`:

```json
{
  "merge": {
    "regenerate": {
      "tests/generated/texts.ts": "node plugins/factory/scripts/texts.ts"
    }
  }
}
```

The key is optional. Without it, no file is regenerated.

## Merges run one at a time

The main session starts a `merger` only when no other merger, integrator, or resolution reviewer runs.
Else it starts the merger when that agent has finished.

## Other jobs after a merge

After a merge, the factory syncs the other approved jobs with the new base branch.
This sync does not resolve conflicts.
A job with a conflict goes back to build.
A job with a pending `merge/conflict.md` is skipped. Its next merge syncs it.

## History
- #294: resolve sync conflicts in the merge in three levels.
