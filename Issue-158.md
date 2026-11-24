# Queue: a rejected or not-planned dependency does not count as done

The queue no longer frees a ticket when its `Depends on` issue was closed as not planned or rejected. Issue: #158.

## How to use it
Write `Depends on #12` in the body of an issue. The ticket stays in `blocked` until #12 is done.

A dependency is done when one of these is true:
- It has the `factory:done` label.
- It is closed as completed and has no `factory:rejected` label.

All other dependencies block the ticket. This includes:
- an open issue,
- an issue closed as not planned,
- an issue closed as completed that has the `factory:rejected` label,
- an issue closed as duplicate or with no close reason,
- an issue that the factory cannot read. The queue gives one warning with a `Fix:` line for it.

The queue lists each blocking dependency in `blockedBy`.

## Example
Issue #5 has `Depends on #4`, and #4 was closed as not planned. Before, #5 ran. Now #5 stays in `blocked` with `blockedBy: [4]`. To free #5, remove the `Depends on #4` line by hand.

## What changed
- `queue` in `plugins/factory/lib/queue.ts` checks the labels and the close reason of each dependency. The helper `isOpen` is now `blocks`.
- `README.md` says that `Depends on #12` holds the issue back until #12 is closed as completed or is done.
- `plugins/factory/skills/run/SKILL.md` says "a dependency that is not done" in place of "an open dependency".
- `plugins/factory/tests/queue.test.ts` has tests for each case above.
