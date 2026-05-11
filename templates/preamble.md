# Standard preamble for web-modernize-temp commands

<!--
  This file documents the prerequisite-check protocol that every command
  in the plugin runs before doing real work. Each command's markdown
  inlines the relevant subset of these checks. Keep this file in sync
  with the command files when checks change.
-->

## Always run

1. **Read `./migration.md`.** If missing, tell the user:
   > "No `migration.md` found in this directory. Run `/web-modernize-temp:init` first to drop the template, then fill it in."
   Then STOP. Do not invent defaults.

2. **Confirm the source root.** Read `migration.md` §2 (Source code root). If it's not the current directory, switch context to that root for file operations.

## Past init

3. **For any command other than `init` and `analyze`:** Read `./analysis/inventory.md`. If missing, tell the user:
   > "No analysis found. Run `/web-modernize-temp:analyze` first."
   Then STOP.

## Past planning

4. **For any command other than `init`, `analyze`, `plan`:** Read `./plan.md`. If missing, tell the user:
   > "No plan found. Run `/web-modernize-temp:plan` first."
   Then STOP.

## Past scaffolding

5. **For any `migrate-*` and `verify`:** Confirm the output directory in `migration.md` §8 exists (default `./modernized/`). If missing, tell the user:
   > "Target directory `<path>` not found. Run `/web-modernize-temp:scaffold` first."
   Then STOP.

## API-target gating

6. **For `migrate-api`:** Confirm `migration.md` §3 declares a non-`none` "Target API framework". If `none`, tell the user:
   > "`migration.md` declares no target API. Skipping API migration. Edit §3 if you want to add an API rewrite to scope."
   Then STOP.

## Source-stack confirmation

7. **For any `migrate-*`:** Confirm `migration.md` §2 source framework is set to a concrete value (not `auto-detect` and not blank). If unresolved, tell the user:
   > "Source framework is still `auto-detect` in migration.md §2. Run `/web-modernize-temp:analyze` to resolve it."
   Then STOP.

## Idempotency rules

- `/web-modernize-temp:init` refuses to overwrite an existing `migration.md` unless `--force` is passed.
- `/web-modernize-temp:analyze` and `/web-modernize-temp:verify` always overwrite their outputs (re-derive cleanly).
- `/web-modernize-temp:plan` writes only if no `plan.md` exists; `--refresh` re-derives but preserves checked rows for items still present in the inventory.
- `migrate-*` commands ask before overwriting an already-translated target file.
