# Reviewers must read the round diff before a verdict

Each reviewer now reads the diff of the round before it writes a verdict. Issue: #212.

## The rule
The code, security, ux, and ui reviewers share one `## Diff` section. It stands directly after `## Code first` in each agent file.

- Read `git diff <base>...HEAD` in the worktree before you write a verdict.
- `build.md`, `checks.md`, and earlier reviews never replace the diff.
- If the diff is not readable, the reviewer does not write `VERDICT: PASS`. It writes `VERDICT: CHANGES` with one `blocker` finding. The finding names the cause, for example the error output of `git diff`.
- The finding uses the place `job.md:<n>`, where `<n>` is the line of `- Base:`.
- A reviewer may say that the round changes nothing in its area only after it reads the diff.

## What this means for operators
A `VERDICT: PASS` now covers the changes of the round. If `git diff` fails, the round review shows a `blocker` with the cause. You do not get a blind PASS.

The verdict values and the first lines of the review files stay the same. The approver, the builder, and `pipeline.md` do not change.

## What changed
- `plugins/factory/agents/code-reviewer.md`, `security-reviewer.md`, `ux-reviewer.md`, and `ui-reviewer.md` have the same `## Diff` section.
- `plugins/factory/tests/agents.test.ts` has a `REVIEW_DIFF` copy of the section and a test that checks its key phrases.
- The tests have a `REVIEW_NO_DIFF` example. It parses with `parseReview` as `CHANGES` with one `blocker`.
- The existing `REVIEW_CHANGES` and `REVIEW_PASS` tests stay unchanged.

## Maintenance note
Plugin tests have no file access, so the test checks a copy of the rule, not the agent files. When you edit the rule, change it word for word in all four agents and in `REVIEW_DIFF`.
