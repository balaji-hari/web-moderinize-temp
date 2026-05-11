---
description: Migrate a shared partial / user control / tag file / layout fragment — translate the reusable building blocks before the pages that use them
argument-hint: <component-path>
---

Translate a shared legacy component (`$1`) — typically a user control (`.ascx`), JSP tag file, layout fragment, partial view, or master page — into a reusable target component.

Use this command BEFORE running `/web-modernize-temp:migrate-page` on a page that consumes the component, so the page can reference an already-migrated child.

## Step 0 — Prerequisites

Read `./migration.md`, `./analysis/inventory.md`, `./plan.md`. If any missing, stop with the right message.

Confirm `$1` exists in the legacy tree and is listed in `analysis/inventory.md` under "Master pages / layouts / partials / shared components". If not, ask the user whether to proceed anyway (probably yes — inventories miss things).

## Step 1 — Gather context

Read:
- The component source at `$1`
- Its code-behind / backing class (if any)
- A sample of 2-3 pages that consume it (from the inventory) — to understand how it's used in context

## Step 2 — Plan

Enter plan mode. Present:
- The component's responsibility (1-2 sentences)
- Inputs it accepts (page-level fields it reads, parameters passed in)
- Outputs / side effects (events, callbacks, navigation)
- Target component path under `modernized/web/src/components/`
- Props contract for the target component (typed)
- Whether it owns state or is purely presentational
- Styling approach (per `migration.md` §3)

Wait for approval.

## Step 3 — Delegate translation

Spawn the **ui-translator** subagent:

> "Translate the legacy shared component at `<legacy-path>` (source framework: `<framework>`, target framework: `<target>`) to a reusable component at `<target-path>`. This is NOT a page — it's a building block other pages will import. Define a typed props contract; surface inputs as props, outputs as callback props. Component library: `<lib>`. Avoid coupling to any specific parent page."

## Step 4 — Parity note

Write `modernized/web/.parity/<component-name>.md` with the same structure as page parity notes (source mapping, deviations, follow-ups).

## Step 5 — Update plan.md

Check the corresponding row in Phase 3 (or wherever it's listed).

## Step 6 — Report

Print files created, the props contract, and any pages that should now be re-migrated because they consumed the legacy version. Suggest: `/web-modernize-temp:migrate-page <page>` for the next consuming page.
