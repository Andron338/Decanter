# Decanter

## Commands
- Build and test: `swift test`
- Local CI (build, test, bundle, package): `Scripts/ci.sh` (`--quick` = build and test only, what pre-push runs)
- Mutation testing (not installed yet; `brew install muter-mutation-testing/muter/muter`): run `muter` on changed code, see the global rules in `~/.claude/CLAUDE.md`.

## Test determinism notes (audit 2026-11-26, nothing fixed yet)
- `Tests/DecanterCoreTests/DecanterCoreTests.swift:724`: `Date().addingTimeInterval(60)` sets a file mtime from the wall clock; use a fixed date.
- `DecanterCoreTests.swift:1189-1201`: the Shell timeout and cancel tests run `/bin/sleep 30` and assert elapsed `< 5s` with a 200 ms sleep; timing-dependent, replace with an injected clock or an explicit signal.
- `UUID()` uses are fine (IDs, unique temp folders).
