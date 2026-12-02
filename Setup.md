# Setup

`/factory:setup` prepares a repo for the factory.
Go back to [Home](Home).

## What setup does

1. It checks the tools: git, gh, the gh login, and the origin remote.
   It also checks the tools and versions of each detected stack. The [Stacks](Stacks) page has the details.
2. It writes `.factory/config.json` and the labels.
3. It applies the repo standard and creates the missing project files.
4. It opens one ticket `chore: introduce static analysis` for the stacks without strict static analysis.
5. It runs a first gate check.

The first call shows a preview. Setup changes the repo only with `apply: true`.
The preview shows each repo setting that differs from the standard, and each new file as a diff.

To let the factory write as its own bot, run `/factory:setup bot`. The [GitHub App](GitHub-App) page has the steps.
To change a setting later, run `/factory:config`. The [Config](Config) page has the keys.

## Repo standard

Setup sets these repo settings:
- Merge: merge commits on, squash and rebase off. The merge commit title is the PR title, and the message is the PR body.
- Delete the branch after a merge. Issues on.
- Secret scanning and push protection on.
- Dependabot alerts and Dependabot security updates on.
- Private vulnerability reporting on.
- Workflow permissions: read. GitHub Actions can approve PRs.
- Actions must be pinned to a full commit SHA (`sha_pinning_required`).
- The ruleset `factory-base-protection`. It blocks a force push and a delete of the base branch.

When GitHub refuses a setting, setup shows it as a gap with a `Fix:` line. The other settings still apply.

## Project files

Setup creates each of these files when it is missing. It never changes a file that exists.

| File | Content |
|---|---|
| `README.md`, `CHANGELOG.md`, `.gitignore`, `.editorconfig`, `SECURITY.md` | Common project files. |
| `LICENSE` | Setup asks for the license. The default is MIT. |
| `.github/pull_request_template.md` | The PR template. |
| `.github/release.yml` | The categories of the generated release notes. |
| `.github/dependabot.yml` | Dependabot updates with Conventional Commits messages. |
| `.github/workflows/conventional.yml` | Checks the PR title and the commits, and sets the `type:` label. |
| `.github/workflows/update-changelog.yml` | Updates `CHANGELOG.md` after a published release. |
| `.github/workflows/tests.yml` | Runs the gate steps of each stack, with SHA-pinned actions. For a php stack, it also sets up php. |

The workflows pin each action to a full commit SHA.
When the lookup of a pin fails, setup skips only `tests.yml` and shows it as a gap. The other files still go in.

## Static analysis ticket

For each stack without strict static analysis, setup lists the stack in `analysis.missing`.
Then it opens one ticket `chore: introduce static analysis` for all of them.
An issue with the same title, open or closed, stops a second ticket.
The [Stacks](Stacks) page lists the markers.

## The wiki check

With the docs target `wiki`, setup also checks the wiki of the repo.

- When the wiki is off, setup turns it on with `gh repo edit --enable-wiki`.
  The preview shows this change as `enableWiki: true`.
  After the change, setup runs the wiki check again in the same call.
- When this change fails, the `Fix:` line names the settings page.
  You need admin rights to turn on the wiki.
- When the wiki repo does not exist yet, open the wiki and create the first page.
- Setup runs a dry-run push to the wiki. The push sends no objects and creates no ref.
  The check is red when git cannot push.
  Then run `gh auth status`. gh needs the `repo` scope, and you need write access.
- The dry-run push skips the pre-push hook.
  Thus a hook of the operator does not run on each setup call, and cannot make the check red.

Do the steps of the `Fix:` line in the browser. Then run `/factory:setup` again.

## Changes
- #134: turn on the GitHub wiki when the docs target is `wiki`.
- #138: check the push access to the wiki.
- #143: run the wiki push check with `--no-verify`.
- #168: apply the security and Actions settings of the repo standard.
- #169: add the base branch ruleset that blocks a force push and a delete.
- #170: add the missing common project files, and never overwrite a file.
- #171: add the PR template, `release.yml`, and `dependabot.yml`.
- #173: add the `conventional.yml` workflow.
- #174: add the `tests.yml` workflow with the gate steps and SHA-pinned actions.
- #175: add the `update-changelog.yml` workflow.
- #184: check the stack tool versions.
- #185: open the static analysis ticket.
- #202: add `/factory:setup bot`.
- #285: skip only `tests.yml` when an action pin lookup fails.
- #290: set up php in `tests.yml` for a php stack.
