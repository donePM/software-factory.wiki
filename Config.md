# Config

The factory reads its settings from `.factory/config.json` in the main checkout.
The file is versioned. It is a protected path, so a job branch cannot change it.
Go back to [Home](Home).

## Change the settings

Run `/factory:config [group]`.
Without a group, the skill goes through all groups. With a group, for example `fastlane`, it asks only about that group.

1. The skill calls `config_describe`. This tool gives each key with its description, its current value, and its default.
2. The skill asks at most 4 questions in each round.
   Each question shows what the key does, the current value, and the recommended value (the default).
   You can always answer "Leave unchanged".
3. The skill shows all changes as one diff, and asks you to confirm.
4. After the confirmation, it calls `config_set` one time for each change.
5. It suggests the commit `chore(factory): update factory config`. It commits only when you agree.

The skill skips `version`, `repo.standard`, and `project.number`. Setup sets them.

A change of `project.enabled` moves data:
- `true` connects the project board and adds each open ticket to it.
- `false` gives a hint. The board stays on GitHub.

## Keys

One schema in the plugin holds the defaults and the checks of all keys.
`config_set` refuses a value that does not pass the check.

| Key | Default | Meaning |
|---|---|---|
| `concurrency` | `4` | The number of jobs that run at the same time. |
| `maxRounds` | `3` | The maximum number of build rounds of a job. |
| `baseBranch` | from setup | The branch that each job starts from and that each PR goes into. |
| `merge.method` | `merge` | The merge method. Only a merge commit is supported. |
| `merge.auto` | off | `true` starts the merge after an `APPROVE` without a human step. |
| `merge.regenerate` | none | Generated files and the command that writes each one. A sync conflict in such a file resolves with the command. See [Merge integrator](Merge-Integrator). |
| `routing.low` | `{ code: haiku }` | The reviewers and models for a low-risk job. |
| `routing.medium` | `{ code: sonnet }` | The reviewers and models for a medium-risk job. |
| `routing.high` | `{ code: sonnet, security: opus }` | The reviewers and models for a high-risk job, and for `/factory:review`. |
| `surfaces` | `ui: { ux: sonnet, ui: haiku }`, `ui-new: { ux: sonnet, ui: sonnet }`, `security: { security: opus }`, `api: { security: opus }` | The extra reviewers for each surface. An API job always gets the [prober](Prober). |
| `checks` | none | The custom checks of the gate. |
| `project.enabled` | `false` | Show the tickets on a GitHub project board. |
| `language` | `English` | The language of the tickets and the agent text. |
| `docs.target` | from setup | `docs` or `wiki`. |
| `queue.hold` | on | `false` starts new issues while a job waits for a human. |
| `fastlane.maxFiles` | `3` | The file limit of the [fastlane](Fastlane). |
| `fastlane.maxLines` | `30` | The line limit of the fastlane. |
| `design.maxRounds` | `2` | The maximum number of [design rounds](Design-Step). |
| `trustedBots` | `["dependabot[bot]", "renovate[bot]"]` | The authors of fork PRs whose code the factory runs. See [PR tickets](PR-Tickets). |
| `protectedPaths` | `[".factory/config.json", ".factory/checks.local.ts"]` | A diff in one of these paths fails the gate. |

## Changes
- #164: add a config schema as the one source for defaults and checks.
- #165: add the `config_describe` and `config_set` tools.
- #166: add `/factory:config` to guide you through the settings.
- #167: run the `project.enabled` change in `config_set`.
- #294: add the `merge.regenerate` key.
