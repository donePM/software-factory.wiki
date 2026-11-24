# Reviewers read the full text before a finding on shortened output

Reviewers no longer give a finding from command output that a host filter cut short. Issue: #236.

## What the rule does
A host output filter can shorten command output. Output that ends in `...` or `…`, or stops in the middle of a sentence, can be shortened. Before a reviewer writes a finding on that text, it reads the full text. It uses the `Read` tool, the `Grep` tool, or a plain command. It gives no finding from shortened output.

This avoids false findings and extra build and review rounds.

## What changed
- The `## Bash` section of `code-reviewer.md`, `security-reviewer.md`, `ux-reviewer.md`, and `ui-reviewer.md` ends with five new lines. The lines are the same in all four files.
- `plugins/factory/tests/agents.test.ts` has the same lines at the end of `REVIEW_BASH`. The new test "reviewers read the full text before a finding on shortened output" checks them. It also checks that each line has at most 20 words.

## What did not change
- The fallback for a rewritten Bash call (`git -C <worktree> ...`, the `Grep` tool, the `Read` tool, the `## Diff` rule) stays.
- Check 8 of the code reviewer still reads each commit message with `git cat-file commit <sha>`. A `...` finding on a commit body is still allowed only when the raw commit shows it.
