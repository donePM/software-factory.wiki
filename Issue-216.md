# Documenter reads the merged diff

The documenter agent now reads the merged diff and the last `build.md` before it writes `docs.md`. The wiki page follows the merged code, not only the spec. Issue: #216.

## What the documenter reads
The agent does these steps in order, before it writes `docs.md`:
1. `job.md` (Issue, Worktree, Base, and Round).
2. `spec.md`.
3. The merged diff: `git -C <worktree> diff <Base>..HEAD`. This step is required.
4. `<jobDir>/round-<Round>/build.md`.
5. `decision.md`, if it exists.
6. `issue.md`, for context only.
7. The live wiki pages in `<jobDir>/wiki`.

## Rules
- If `spec.md` or `build.md` and the diff differ, the page describes the diff. The diff wins.
- If the git command fails or the diff is empty, the agent writes `STATUS: BLOCKED`. `## Summary` gives the command and the error.
- If `build.md` does not exist, the agent continues. It names the missing file in its final report.

## What the operator sees
The final report of the documenter has two fixed lines:
```
Wrote <jobDir>/docs.md.
Diff: <Base>..<head>
```
Both hashes are full hashes. `<head>` comes from `git -C <worktree> rev-parse HEAD`. Use the `Diff:` line to check which range the page describes.

## Known limit
When `job_sync` recreates a missing worktree, `<Base>..HEAD` can include commits of other jobs. A later issue can fix this with a merge commit field in `job.md`.

## What changed
- `plugins/factory/agents/documenter.md`: `## Read` is a numbered list with required steps, the diff-wins and BLOCKED rules, and the `Diff:` report line.
- `plugins/factory/tests/agents.test.ts`: three new tests check the read steps, the rules, and the report lines.
