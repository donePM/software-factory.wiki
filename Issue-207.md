# Shorter sentences in the agent language blocks

The language block of each agent now follows the 20-word rule of `plugins/factory/ste.md`. Issue: #207.

## What changed
- The long "Keep these parts in English" sentence is now split into short sentences. Each sentence stands on its own line.
- The change covers 11 agent files:
  - Nine job agents: `approver`, `builder`, `code-reviewer`, `documenter`, `intake`, `security-reviewer`, `spec-writer`, `ui-reviewer`, `ux-reviewer`. They share one block, word for word.
  - `planner` and `auditor`. Each has its own block.
- The meaning of the rules is the same. All listed parts and keywords stay in English (for example `DECISION:`, `STATUS:`, `AC-<n>`, `Fix:`).
- `plugins/factory/ste.md` is not changed.

## Tests
`plugins/factory/tests/agents.test.ts` has two new tests:
- "job language block keeps each part in English" checks the nine-agent block against the `JOB_LANGUAGE` copy.
- "agent language blocks have no sentence over 20 words" checks the job, planner, and auditor blocks.

The planner and auditor tests still pass. Plugin tests have no file access, so the test file holds copies of the blocks. When you edit a language block, edit the copy in the test too.
