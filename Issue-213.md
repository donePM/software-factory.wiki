# Commit findings no longer loop the build-review cycle

Issue: #213.

## Why

`job_advance` with `to: review` pushes HEAD before the reviewers start. Each commit under review is already pushed. The builder cannot rewrite it. Before this change, a bad commit message was a `blocker`, so the job went back to build and looped until the round limit.

## What changed

- **Code reviewer, check 8 (Commits).** Each finding on a commit message is now a `nit`. This includes an STE finding on a commit body from check 5. The finding line is:
  `N. [nit] commit <short sha>: <problem>. Fix: none, the commit is pushed.`
- **Code reviewer, verdict rule.** A commit finding never gives `VERDICT: CHANGES`. Only a `blocker` or a `should` does.
- **Code reviewer, `...` findings.** The reviewer still reads each commit with `git cat-file commit <sha>`. It gives a `...` finding only when the raw commit shows it.
- **Approver.** The approver copies each `[nit] commit` finding of `review-code.md` (last round) into `## Checks` of `decision.md`. It writes one `- Commit note: <the finding>` line for each finding. A commit note is not a reason to escalate.
- **Tests.** `agents.test.ts` checks the new check 8 text, the verdict rule, and the approver text word for word. `review.test.ts` checks that `parseReview` accepts `VERDICT: PASS` with only a `[nit] commit <sha>: ...` finding. It still rejects `VERDICT: CHANGES` with only nits.

## What to expect

- A commit problem shows up as a `- Commit note:` line in the decision comment on the issue.
- A commit without the `Refs: #<issue>` footer can now reach the merge with only a note. The gate checks only the commit header.

## Not changed

- No squash at merge, no rebase, no amend, no force push.
- No parser rule in `lib/review.ts` that rejects a `blocker` or `should` on a commit.
- `maxRounds` and the transition table.
