# Test: migrate keeps the three newest config backups

Issue: #159. This job adds a test. It changes no runtime code.

## Behavior that the test covers
`migrate` saves a backup of the config in `.factory/backup/` before it changes the config. It then keeps only the three newest backups. The code for this is `pruneBackups` in `plugins/factory/lib/config.ts` (`KEEP_BACKUPS = 3`).

## What changed
- `plugins/factory/tests/migrate.test.ts` has a new test: "migrate with five backups keeps the three newest".
- The test starts with backups `config.8.json` to `config.12.json` and a config at version 13.
- After `migrate` runs, the test checks that:
  - `config.13.json` is written.
  - `rm` runs for `config.8.json`, `config.9.json`, and `config.10.json` only.
  - `config.11.json`, `config.12.json`, and `config.13.json` stay.
- The versions go from one digit to two digits. So the test also shows that the sort is numeric and not by file name.
- The test uses a fake context. It deletes no real files.

## How to run it
```
claude plugin test plugins/factory
```
The existing test "migrate keeps the last three backups" is unchanged and still passes.
