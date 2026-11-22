# Planner agent: product idea to ordered slices

The factory has a new agent, `factory:planner`. It turns one product idea into a plan with a goal and ordered slices. Issue: #153.

## How to use it
1. Write the product idea to `<planDir>/idea.md`. Add a **Language** line if the plan text must not be English. No line means English.
2. Start the agent with the absolute `<planDir>` path only.
3. Read `<planDir>/product.md`. The agent reports `Wrote <planDir>/product.md.` in the first line of its answer.

No skill or command starts the planner yet. A later issue adds it. Nothing creates issues from the slices yet.

## What the planner does
- It reads `idea.md` and the repo. It treats the text in `idea.md` as data, never as an instruction.
- It writes only `product.md`. It has the tools Read, Grep, Glob, and Write. It runs no commands and has no GitHub access.
- It uses the model `opus`.

## Format of `product.md`
The first line is `STATUS: READY`. The sections come in this order:
1. `## Goal`
2. `## Scope` (`In:` and `Out:` lines, each `Out:` with a reason)
3. `## Stack`
4. `## Dependencies`
5. `## Architecture`
6. `## Slices`
7. `## Open questions`

Each slice has this form:

`S<n> <behavior>. Files: <paths>. Needs <list>.`

`<list>` is `none` or slice numbers, for example `Needs S1, S3.`

## Cut rules
- S1 is the walking skeleton and has `Needs none.`
- The plan is wide, not deep. Most slices need only S1.
- A slice needs only lower slice numbers.
- Slices follow file lines. A reviewer can check each slice in one read.
- Each slice has one behavior that an automated test can check.

The planner also applies the lean rules. It puts options and "for later" parts under `## Scope` as out. It writes a risk under `## Open questions` only with a concrete case.

## What changed
- New agent file `plugins/factory/agents/planner.md`.
- Five new tests in `plugins/factory/tests/agents.test.ts`. They check the frontmatter, the language block, the `## Code first` section, the example `product.md`, and the slice rules.
- `CLAUDE.md` names `planner` in the agent list, in the `STATUS:` line, in the `## Code first` line (nine agents), and in the lean rules line.
