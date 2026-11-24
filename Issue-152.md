# Notification when a job waits for a human

The factory now tells the operator when a job needs them. Issue: #152.

## What you see
When a factory tool moves a job into a waiting state, the session shows one toast and one native OS notification. The waiting states are `needs-info`, `needs-human`, `approved`, and `needs-design`.

The text is one line: `#<n>` and the same hint as in `/factory:status`. Example: `#152 approved: /factory:merge 152`.

## When it does not notify
- A move into a running state (`intake`, `spec`, `build`, `review`, `docs`).
- A move into `done` or `rejected`.
- A move where the state does not change, for example `needs-human` to `needs-human`.
- A label change that you make directly in GitHub. The plugin sees only its own tool calls.

## Limits
- The text holds only the issue number, the hint, and the repo name. It holds no issue text.
- The text for `needs-human` does not give the stop cause. It says to answer in the issue and then run `/factory:run <n>`.
- A failed notification never fails the tool. If the toast fails, the native notification still runs.

## What changed
- `plugins/factory/lib/notify.ts` (new): `withWaitNotify(ctx, tracker, cfg)` wraps `tracker.setState`. It collects each move into a waiting state. `flush()` sends one notification for each move.
- `Ctx` has an optional `notify?: (text: string) => Promise<void>`. If it is missing, `flush()` does nothing.
- `makeCtx` in `hooks/tools.ts` sets `notify` to call `$.ui.toast` and `$.ui.notify` one time each.
- `boarded` in `hooks/tools.ts` wraps the GitHub tracker with `withWaitNotify` before `withBoard`. It calls `flush()` also when the tool throws. So `job_advance` and the `merge` round limit (`needs-human`, then `sync-conflict-limit`) both notify.
- Tool results and `FactoryError` results stay the same.
- `WAITING` in `lib/queue.ts` is now exported.
- Tests: `tests/notify.test.ts` (new) and `tests/tools.test.ts`.
