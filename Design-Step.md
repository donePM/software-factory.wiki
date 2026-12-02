# Design step

A job that adds a new user interface gets design drafts before the spec.
You choose one draft. Then the spec writer writes the spec for that draft.
Go back to [Home](Home).

## When it runs

The intake gives the surfaces of the change.
A job with the `ui-new` surface gets the design step.
Other jobs go to the spec writer at once.

## How it works

1. `job_advance` with `to: spec` returns `designDir`, for example `<jobDir>/design/round-1`.
2. The `designer` agent writes 2 or 3 HTML drafts (A, B, and C) in this folder.
   It takes a screenshot of each draft and writes `design.md`.
3. `job_advance` with `to: needs-design` uploads the screenshots and the HTML drafts to the `factory-assets` branch.
4. It writes the `<!-- factory:design -->` comment on the issue.
   The comment shows the screenshots and links each HTML draft from its `- File:` line.
   You open or download a draft from this link.
5. The job waits in `needs-design` for you.

## Choose a draft

Run `/factory:choose <n> <draft>`, for example `/factory:choose 42 B`.
The command posts the comment `/choose B` on the issue and resumes the job as `/factory:run <n>`.
You can also write the comment `/choose <draft>` on the issue yourself. Then run `/factory:run <n>`.

The factory then does this:
- It adds the line `Chosen: <draft>` to the design comment.
- It writes `<jobDir>/design/choice.md` with the draft, the folder, and the design text.
- The spec writer reads `choice.md` and writes the spec for the chosen draft.

Only a comment of the operator counts. The newest operator comment after the design comment decides.
A letter that is not one of the drafts gives the error `bad-choice`.
No operator comment gives the error `no-choice`.

## Ask for new drafts

Write a comment on the issue with the changes that you want. Then run `/factory:run <n>`.
The designer writes a new round of drafts from your feedback.

| Key in `.factory/config.json` | Default | Meaning |
|---|---|---|
| `design.maxRounds` | `2` | The maximum number of design rounds. After the last round, the job goes to `needs-human`. |

## Images on the factory-assets branch

The `assets_upload` tool commits images to the orphan branch `factory-assets`.
The path is `<issue>/<round>/<name>`. The tool uses the Git Data API and never force-pushes.
It returns URLs that are pinned to the commit SHA, so an earlier URL stays valid.
The tool takes only files below `.factory/jobs/`. It takes png, jpg, gif, and webp images.
The design step also takes the HTML drafts.

The `ui-reviewer` saves screenshots in `round-N/screenshots/`.
`job_advance` uploads these PNG files in the same way and shows them in the `<!-- factory:round-N -->` comment.

## Limits

- The `factory-assets` branch is as public as the repo. Do not put secrets in a draft or a screenshot.
- The factory never deletes the images on the `factory-assets` branch.
- A design comment holds at most 3 drafts (A to C).

## Changes
- #191: store images on the `factory-assets` orphan branch with SHA-pinned URLs.
- #192: add the designer agent that writes 2 or 3 HTML drafts with screenshots.
- #193: add the `needs-design` step, `/factory:choose`, and design rounds.
- #194: upload the ui-reviewer screenshots and show them in the round comment.
- #287: link the HTML drafts in the design comment.
