# Engine types fallback in the gate

The gate now finds the engine types when the session runs a different Claude Code version than `claude --version`. Issue: #234.

## How it works
A Claude plugin with a `tsconfig.json` type-checks against the engine types of Claude Code. The gate copies them to `.claude-plugin/types/claude-code/index.d.ts`.

1. The gate looks for the types of the version from `claude --version`.
2. If it finds none, it takes the newest version under `/private/tmp/claude-*/bundled-skills/`. The version folders are sorted numerically.
3. If no version has types, the type check exits with code 69.

`job_create` and `job_sync` use the same logic, so they get the same fallback.

## What you see in `checks.md`
After the step table, `checks.md` has one line:

- Same version: `Engine types: X.`
- Fallback: `Engine types: X. Note: \`claude --version\` is Y, so the gate used the types of X.`

The note does not change the verdict.

## When no types exist
The type check step prints `engine types not found for <wanted>, found: none: ...` to stderr and exits with 69. The gate then writes a `## Host problem` line:

`typecheck (claude-plugin): engine types not found for <wanted>. Found: none. <fix>`

If the stderr has no version, the gate writes `unknown`. To fix it, restart Claude Code and open the `plugin-authoring` skill once. A tsc error (exit 1 or 2) is still not a host problem.

## What changed
- `lib/stacks/claude-plugin.ts`: `typesSource` has the fallback and prints `engine types: used <used>, wanted <wanted>`.
- `lib/stacks/claude-plugin.ts`: the `engine types` setup check passes when any version has types under `bundled-skills/`.
- `lib/gate.ts`: the gate writes the `Engine types:` line and the new host problem text.
- `docs/setup.md`: section 7 describes the fallback.
