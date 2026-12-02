# Stacks

A stack tells the gate which steps to run for a part of the repo.
Setup detects the stacks and writes them to `.factory/config.json`.
Go back to [Home](Home).

## Supported stacks

The factory knows these stacks: `claude-plugin`, `node`, `php`, `go`, `rust`, `python`, `swift`, and `dotnet`.
A step of a task runner file (`Makefile`, `justfile`, `Taskfile.yml`, `mise.toml`) wins over the default step.
The [Pipeline](Pipeline) page has the task runner rules.

| Stack | Detected from | Default steps |
|---|---|---|
| `php` | `composer.json`. Variants: `laravel`, `symfony`, `plain`. | install `composer install --no-interaction --no-progress`; format `pint --test`, or `php-cs-fixer` when its config exists and there is no `pint.json`; lint `rector process --dry-run`; typecheck `phpstan` (level max without a config), or `psalm` when only a psalm config exists; test `php artisan test`, `phpunit`, or `pest`; audit `composer audit`; start `php artisan serve` (laravel) or `php -S 127.0.0.1:$PORT -t public` (symfony). |
| `go` | `go.mod` or `go.work`. | install `go mod download`; format `gofumpt -l` (any output fails); lint `golangci-lint run ./...`; typecheck `go vet`; build `go build`; test `go test -race`; audit `govulncheck`; start `go run <entry>` for a server (for example chi or gin). |
| `rust` | `Cargo.toml`. | install `cargo fetch`; format `cargo fmt --all --check`; lint `cargo clippy --all-targets` with `-D warnings -D clippy::pedantic`; typecheck `cargo check --all-targets`; build; test; audit `cargo deny check` when `deny.toml` exists, else `cargo audit`; start `cargo run` for a server. |
| `python` | `pyproject.toml` or `setup.py`. The package manager is uv, poetry, or pip. | install; format `ruff format --check`; lint `ruff check`; typecheck `mypy --strict .`; test `pytest`, or `manage.py test` (django); audit `pip-audit`; start `manage.py runserver` (django) or `uvicorn` (fastapi). |
| `swift` | A Swift package, or an Xcode project. | Package: `swift package resolve`, `swift-format lint --strict --recursive`, `swiftlint lint --strict`, `swift build` with Swift 6 strict concurrency and warnings as errors, build, test. App: `xcodebuild`. |
| `dotnet` | A .NET project or solution. | restore; `dotnet format --verify-no-changes`; build with warnings as errors and nullable on; test; NuGet audit; start `dotnet run --project` for the web variant. |

For `php`, a composer script with the name of a step wins over the default step. This is not true for `install`.

The swift app variant needs full Xcode. Without it, its steps are skipped as "Not runnable here".

## Start step

The gate skips the default `start` step of a stack. A default start step only serves the app for the prober and the UI review.
A `start` step that you configure runs in the gate:
- It runs in its own process group, with the job port as `PORT`, and with a timeout of 60 s.
- It passes when the port answers on `127.0.0.1:$PORT`, or when the process still runs after 30 s.
- Then the gate stops the process group: the process and its children.
- When the process exits before that, the step gets its exit code.

## No step ran

When the gate skips every step as not runnable, it fails with a `## No step ran` section.
Code that no step tested must not pass.
Install the missing tool (for swift, full Xcode), or run the gate on a machine that has it.

## Tool versions

The doctor checks the tools of each detected stack.
For `node`, `php`, `go`, and `python3`, it also compares the installed version with the version that the project wants, for example `engines.node` in `package.json`.
The lowest version in the wanted text is the minimum. For example, `^8.2 || ^9.0` wants at least 8.2.
- When the repo has `mise.toml`, `.mise.toml`, or `.tool-versions`, the fix is `mise install`.
- Else the fix is a `brew` command.

Setup runs an install command only after you agree.

## Static analysis ticket

Setup checks each stack for strict static analysis:

| Stack | Marker |
|---|---|
| `node` | `"strict": true` in `tsconfig.json` |
| `php` | a phpstan or psalm config |
| `go` | a `.golangci.*` file |
| `rust` | `clippy.toml`, or `[lints.clippy]` in `Cargo.toml` |
| `python` | `mypy.ini`, `pyrightconfig.json`, `[tool.mypy]`, or a similar config |
| `swift` | `.swiftlint.yml` |
| `dotnet` | `Directory.Build.props` with `TreatWarningsAsErrors` |

For the stacks without a marker, setup opens one ticket `chore: introduce static analysis` with the label `factory`.
An issue with the same title, open or closed, stops a second ticket.

## Baseline growth

The gate fails with a `## Baseline grown` section when a baseline file has more entries than at the merge base.
A baseline may only shrink. Fix the new findings instead.
The check covers `phpstan-baseline.neon`, `phpstan-baseline.php`, `psalm-baseline.xml`, the swiftlint baseline, and the golangci baseline.
A new baseline file is allowed.

## Changes
- #178: add the php stack.
- #179: add the go stack.
- #180: add the rust stack.
- #181: add the python stack.
- #182: add the swift stack.
- #183: add the dotnet stack.
- #184: check the stack tool versions, and offer `mise install`.
- #185: open a static analysis ticket for an existing project.
- #186: fail the gate when a static analysis baseline grows.
- #283: stop a start step that never exits.
- #291: fail the gate when every step is skipped as not runnable.
