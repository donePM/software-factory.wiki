# Reviewer fallback for rewritten Bash calls

Reviewers no longer stop when a rewrite hook breaks their `git diff` or `grep` call. Issue: #222.

## Why the calls failed
A user `PreToolUse` hook can rewrite a Bash command, for example `git diff` to `rtk git diff`. The factory guard judges the command before the rewrite and allows it. The new command then goes to the permission check. It matches no allow rule. A background agent cannot answer the prompt, so the call fails.

The plugin cannot change what a user hook writes. So the fix is a fixed fallback in the reviewer text.

## What reviewers do now
The four reviewer agents (`code-reviewer`, `security-reviewer`, `ux-reviewer`, `ui-reviewer`) have the same `## Bash` section. When a Bash call fails with an error that names an `rtk` command, the reviewer:

1. Does not run the `rtk` command and never adds `rtk` itself.
2. Runs the plain command once more as `git -C <worktree> ...`.
3. Uses the `Grep` tool to search and the `Read` tool to read a file.
4. Writes no `VERDICT: PASS` if `git diff` still fails (the `## Diff` rule).

## How to stop the failed calls
The fallback does not remove the cause. To stop the failed calls, do one of these steps (see the README):
- Make the hook skip input where `agent_type` starts with `factory:`.
- Add a narrow allow rule such as `Bash(rtk git:*)`. Never allow `Bash(rtk:*)`: it also allows `rtk gh`.

## What changed
- The four reviewer agent files have the `## Bash` section after `## Code first`.
- `README.md` adds one sentence about the fallback to the paragraph on rewrite hooks.
- `tests/agents.test.ts` checks that the four reviewers share the section word for word.
- `tests/guard.test.ts` checks that a rewritten `git diff` and `grep` pass the guard. The guard still denies `rtk gh pr list` and `rtk git push origin HEAD`.
- The guard code does not change.
- Other Bash agents (`builder`, `approver`, `auditor`, `documenter`) have no such section yet.
