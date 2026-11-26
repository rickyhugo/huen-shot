# Instructions

## Coding style

- Single-letter ASCII identifiers are forbidden in Zig and Lua files (`scripts/check-names.lua` enforces this).

## Checks

Run `mise run check` and `mise run test` before committing. Pre-commit runs `zig build test` on code changes and `hk` validates Conventional Commit titles.
