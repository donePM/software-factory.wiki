# Raw commit reads in review and build (#206)

The code-reviewer and the builder now read commit messages with `git cat-file commit`. A host output filter can shorten `git log` output. The shortened text looked like a body that ends in `...`. This caused false findings and extra build rounds.

## What changed
- Code-reviewer, check 8 (**Commits**):
  - It lists the commits with `git rev-list <base>..HEAD`.
  - It reads each message with `git cat-file commit <sha>`.
  - It must not use `git log`.
- A finding for a body that ends in the middle of a sentence, or that contains `...` or `…`, is a `should`. The reviewer gives it only when the `git cat-file commit <sha>` output shows it.
- Builder, `## Commits`, step 3: the builder reads its commit with `git cat-file commit HEAD`, not with `git log -1 --format=%B`. It still checks that the body ends in a full sentence. If not, it amends the commit with `git commit --amend -F <roundDir>/commit-msg.txt`.

## What stays the same
- A bad Conventional Commits title or a missing `Refs: #<issue>` footer is still a `blocker`.
- A cut body is still a `should`.
- The builder example commit body still ends in a full sentence.
- The gate commit check in `lib/gate.ts` is not changed. It does not use the Bash tool, so no host filter shortens it.

## Tests
`plugins/factory/tests/agents.test.ts` holds word-for-word copies of the check 8 text and the builder commit steps. The new tests check the `git rev-list` and `git cat-file` phrases, the filter sentence, the "only when the raw commit shows it" rule, and the unchanged severity levels.
