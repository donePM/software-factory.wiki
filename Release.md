# Release

`/factory:release` proposes the next version and creates a draft release on GitHub.
A person publishes the draft.
Go back to [Home](Home).

## How to use it

1. Run `/factory:release`.
2. The skill shows the last tag, the proposed version, and the merged PRs with their type.
   It creates nothing yet.
3. Say yes to create the draft. The skill gives the URL of the draft release.
4. Open the draft on GitHub and publish it.

## How the version is found

The `release` tool reads the PRs merged into the base branch since the highest `vX.Y.Z` tag.
It takes the type of each PR from its `type:` label first, then from the PR title.
The `conventional.yml` workflow of the repo standard sets these labels.

| Merged PRs | Next version |
|---|---|
| A breaking change | major. Before 1.0.0: minor. |
| A `feat` PR | minor |
| A `fix` PR | patch |

With no tag, the tool starts from `v0.0.0`.
With `apply: true`, it creates a draft release with notes that GitHub generates.

When no `feat`, `fix`, or breaking PR was merged, the tool stops with the error `nothing-to-release`.
Then no release is necessary.

## Limits

- The factory never publishes a release.
- The commit date of the tag stands for the release time.
- The tool reads at most 1000 merged PRs.

## Changes
- #172: add `/factory:release` to draft a release with a SemVer proposal.
