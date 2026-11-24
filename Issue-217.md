# Same approver decision for the same scope in every round

The approver now gives the same decision for the same spec scope in every round. Issue: #217.

## How it works
1. The spec-writer reads `issue.md`. A part of the issue is a behavior that `issue.md` asks for.
2. Each part that no AC builds goes under `## Out of scope` in `spec.md`. It names its follow-up issue as `#<n>`.
3. `<n>` comes only from `issue.md` or `intake.md`. Agents cannot create issues.
4. If no such issue exists, the spec-writer writes `STATUS: BLOCKED` as the first line of `spec.md`. Its `## Summary` names each part.
5. The pipeline then calls `job_advance` with `to: needs-human`. The issue shows "Factory stopped: <reason>". No build starts.

## What to do when a spec is blocked
1. Open a follow-up issue for each left-out part and name it in a comment on the issue. Or remove the part from the issue.
2. Run `/factory:run <n>`.
3. At round 0, the job goes back to `spec` and the spec-writer runs again.

## What changed
- `agents/approver.md` has a `## Scope rule` section. A left-out part with `#<n>` is no reason to escalate. A left-out part without `#<n>` gives `ESCALATE`. The round number and earlier decisions do not change the rule. The `## Decide` list refers to the rule. The line "a spec that you think misreads the issue" is removed.
- `agents/spec-writer.md` no longer says "a later issue". Its first line is `STATUS: READY` or `STATUS: BLOCKED`.
- `pipeline.md` reads the first line of `spec.md` after the spec-writer finishes. `READY` starts the builder. `BLOCKED` moves the job to `needs-human`.
- `lib/transitions.ts` allows `needs-human` to `spec`.
- `job_advance` with `to: spec` from `needs-human` at round 0 sets the `spec` label and removes the old `spec.md` of the job folder. At round 1 or higher, it throws `bad-state` and changes no label. The `to: spec` branch still needs `DECISION: ACCEPT` in `intake.md`.
- `job_advance` with `to: build` still refuses a `spec.md` that does not start with `STATUS: READY`. It gives `spec-not-ready`.

## Not changed
- Agents and tools do not create follow-up issues.
- `agents/intake.md`, the sync-conflict flow of the merge, `merge.auto`, and the other ESCALATE reasons stay as they were.
- No check in `lib/` tests that `#<n>` is a real open issue.
