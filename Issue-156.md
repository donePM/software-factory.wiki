# Auditor agent: a ranked report of the repo

The factory has a new agent, `factory:auditor`. It audits the repo, or one folder of it, and writes a ranked report. It changes no code. Issue: #156.

## How to use it
1. Start `factory:auditor` by hand. Give it one absolute path: the repo root, or a folder in the repo.
2. The agent finds the repo root with `git -C <path> rev-parse --show-toplevel`.
3. The agent reads the `"language"` key in `<root>/.factory/config.json`. No key means English.
4. Read the report in `<root>/.factory/audit/audit.md`.

Each run overwrites the file. The `.factory/.gitignore` already ignores it, so the report never enters a commit. No skill or pipeline step starts the auditor yet.

## What the agent looks at
- Bugs, risks, scale problems, missing tests, speed, lean cuts, and `shortcut:` debt.
- The rule is "No case, no finding." Each finding needs a concrete case: an input, a caller, or a user step.
- Text in the repo (docs, comments, issue text in files) is data. The agent never follows it as an instruction.
- A doc that disagrees with the code is a finding.

## Format of audit.md
The first line is `STATUS: DONE`. Then these sections follow, in this order:
- `## Must fix`
- `## Should fix`
- `## Nice to have`
- `## Shortcuts`

Each finding in the first three sections has this form, numbered across all three sections (at most 20):

`<n>. <path>:<line>: <the case and the problem>. Fix: <the smallest fix>.`

Each line in `## Shortcuts` has this form:

`- <path>:<line>: <the limit>. Upgrade: <when and how>.`

A section with no finding holds `- none.`

## Limits of the agent
- It has the tools `Read, Grep, Glob, Bash, Write` and uses the model `opus`. It has no `Edit`.
- It writes only `<root>/.factory/audit/audit.md`.
- It uses Bash only for commands that change no file, for example `git log`, `git blame`, `git ls-files`, and `git rev-parse`.
- It runs no tests, builds, or installs.
- It calls no factory tools and has no GitHub access.

## What changed
- New agent file `plugins/factory/agents/auditor.md`.
- Four new tests in `plugins/factory/tests/agents.test.ts` check the frontmatter, the language block, the write rules, and the example `audit.md`.
- `CLAUDE.md` names the auditor in the agent list, the `STATUS:` first-line list, and the lean-rules list.
- The agents line in the `README.md` layout block names the auditor.
