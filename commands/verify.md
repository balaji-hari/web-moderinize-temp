---
description: Parity tests for the most recently migrated unit (or a specified one) — proves behavioral equivalence between legacy and modernized
argument-hint: [page-or-api-path] [--with-e2e]
---

Verify that a migrated unit behaves equivalently to its legacy counterpart. Default mode: characterization tests in the target test framework. With `--with-e2e`: add a Playwright/Cypress side-by-side run if both legacy and modern are runnable.

## Step 0 — Prerequisites

Read `./migration.md`, `./plan.md`. If any missing, stop with the right message.

Determine the unit to verify:
- If `$1` is provided, verify that unit.
- Otherwise, find the most recently checked `- [x]` row in `plan.md` and use it.

The unit must appear as checked in `plan.md` — meaning a `migrate-*` command has been run for it. If not, refuse:

> "`<unit>` is not yet marked as migrated in plan.md. Run the appropriate `/web-modernize-temp:migrate-*` command first."

## Step 1 — Locate legacy & modern artifacts

For a page: legacy at `$1`, modern at the path recorded in the parity note `modernized/web/.parity/<name>.md`.
For an API: legacy at `$1`, modern at the path recorded in `modernized/api/.parity/<name>.md`.

If no parity note exists, the migration may have failed mid-way — tell the user and stop.

## Step 2 — Delegate test design

Spawn the **parity-tester** subagent:

> "Design parity tests for the migrated unit `<unit>`. Read the legacy source at `<legacy-path>` AND the modernized source at `<modern-path>` AND the parity note at `<parity-path>`. For each observable behavior the parity note claims is preserved, write one test case (concrete input → expected output) in the target test framework (`<from migration.md §6>`). Write to `<modernized-tree>/test/parity/<unit>.{spec,test}.<ext>`. The tests should be runnable without the legacy app — derive expected outputs by reading the legacy logic, not by running it."

## Step 3 — Run characterization tests

Execute the test runner against the new test file. Use the command appropriate for the target stack (per `migration.md` §6):

| Target test framework | Command |
|---|---|
| Vitest | `cd modernized/web && npx vitest run test/parity/<unit>` |
| Jest | `cd modernized/web && npx jest test/parity/<unit>` |
| xUnit (.NET) | `cd modernized/api && dotnet test --filter "FullyQualifiedName~Parity.<Unit>"` |
| JUnit 5 | `cd modernized/api && mvn test -Dtest='Parity<Unit>Tests'` |
| pytest | `cd modernized/api && pytest test/parity/test_<unit>.py` |

Show output. If any test fails, show the specific failure and stop — do NOT auto-fix from this command (the team or `/web-modernize-temp:migrate-page` should diagnose).

## Step 4 — End-to-end parity (optional, `--with-e2e`)

If `--with-e2e` was passed AND the legacy app is runnable locally:
- Spin up legacy and modern both on local ports (instructions in `modernized/dev-proxy.config.js` from scaffold step)
- Run Playwright tests that visit the same route on both, take screenshots, and assert DOM-text equivalence for key fragments
- Save artifacts to `analysis/verification/<unit>/screenshots/`

If `--with-e2e` was passed but the legacy app isn't runnable (`migration.md` §2 doesn't declare a runnable host), warn:

> "End-to-end parity requires the legacy app to be running locally. Skipping --with-e2e."

## Step 5 — Write verification report

Write `analysis/verification/<unit>.md`:
- Tests written (count, paths)
- Tests passed / failed
- Behaviors confirmed equivalent (list)
- Behaviors NOT confirmed (gaps — tests that couldn't be written, behaviors that diverge by design per the parity note)
- Recommendation: ✓ ready to merge, ⚠ needs SME review, ✗ blocked

## Step 6 — Report

Print: path to the verification report, summary line (e.g., "12/12 parity tests passed; 2 behaviors require SME review"). Suggest next step: `/web-modernize-temp:status` or the next migration.
