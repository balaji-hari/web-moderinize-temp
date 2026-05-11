---
description: Migrate one legacy page/view to a target frontend component or route — idiomatic translation with a parity note
argument-hint: <page-path> [--keep-styles]
---

Translate a single legacy page (`$1`) to the target UI framework. This is the highest-volume command in the workflow; expect to run it many times.

## Step 0 — Prerequisites

Read `./migration.md`, `./analysis/inventory.md`, `./plan.md`. If any missing, tell the user which command to run and stop.

Confirm `$1` exists in the legacy tree and appears as an unchecked row in `plan.md`. If not in the plan, ask whether to add it. If already checked, ask whether to re-migrate (and back up the existing modernized file to `<file>.bak`).

Confirm `migration.md` §2 source framework is concretely set (not `auto-detect`). If not → run `/web-modernize-temp:analyze`. Stop.

## Step 1 — Gather context

Read:
- The page file at `$1` (markup + inline scripts/scriptlets/expressions)
- The code-behind / controller backing this page (e.g., `$1.cs` for WebForms, the action class for Struts, the `@Controller` method for Spring MVC) — use the dependency map in `analysis/inventory.md`
- The master/layout/template this page extends
- Every partial / user-control / tag file referenced (sub-views)
- The relevant entries in `analysis/risks.md`

If any referenced partial hasn't been migrated yet AND is referenced by 2+ pages, recommend running `/web-modernize-temp:migrate-component` on it first. The team may still proceed in-place, but flag it.

## Step 2 — Plan the translation

Enter plan mode. Present:
- Source files in scope (with line counts and complexity proxy)
- Target output: file path under `modernized/web/`, route/path it will be reachable at
- Component decomposition: which inner components will be extracted, which stay inline
- State strategy: what was server state (ViewState / Session / request attributes) → where it lives now (component state / context / server fetch / URL)
- Data dependencies: which APIs or DB calls happen; if the API hasn't been migrated yet, the page will call the legacy API through the dev proxy — note this
- Auth requirements (from §5 + the page's own gates)
- Behavioral changes you intend to make (e.g., progressive enhancement of a wizard step) — get approval for each
- Unknowns or hazards from `analysis/risks.md` that apply

Wait for approval.

## Step 3 — Delegate the translation

Spawn the **ui-translator** subagent:

> "Translate the legacy page at `<legacy-path>` (source framework: `<framework from migration.md §2>`, target framework: `<target from §3>`) to an idiomatic component at `<target-path>`. Source files to read: <list>. Component library: `<from §3>`. State management: `<from §3>`. Styling: `<from §3>`. Constraints from migration.md §9: <relevant constraints>. Risks to handle: <relevant from risks.md>. Write the component using current target-framework idioms — do NOT mirror legacy structure 1:1. Capture deliberate deviations in a parity note."

If `--keep-styles` was passed, instruct the translator to preserve legacy CSS classes / styles verbatim where possible (used when the team wants pixel-stable migration).

## Step 4 — Parity note

After the translator returns, ensure (or write) `modernized/web/.parity/<page-name>.md`:
- **Source files** → target file mapping table (path:lines)
- **Server state translated to:** (component state / context / server data / URL params) per piece
- **Behaviors preserved** — explicit list of behaviors carried over verbatim
- **Deliberate deviations** — list each with rationale (e.g., "wizard now uses URL params per step instead of ViewState; allows browser-back to work")
- **What was NOT migrated** — dead code, unreachable branches, deprecated features
- **Follow-ups** — items requiring later attention (other pages, missing API endpoints)

## Step 5 — Wire it up

- Register the new component in the target app's router (per `migration.md` §3 "Routing").
- If the legacy URL must be preserved (per §9), add a route alias or a redirect from legacy URL → new route.
- Make sure layout/navigation is updated so the page is reachable from existing nav (if it should be).

## Step 6 — Hand-off self-checks (do NOT run external tooling here; verify does that)

- TypeScript compile errors? Fix.
- Lint errors? Fix.
- Unused imports? Remove.
- Console.log left in by the translator? Remove unless useful.

## Step 7 — Check the plan row

Use Edit to flip the corresponding `- [ ]` row in `plan.md` to `- [x]`. The row matcher should be the legacy path you migrated; if your row format differs from `analysis/inventory.md`'s naming, fix the discrepancy.

## Step 8 — Report

Print:
- Files created (target component + parity note)
- Behaviors preserved (count) and deliberate deviations (count)
- Follow-ups recorded
- Suggested next step: `/web-modernize-temp:verify $1` to confirm behavioral parity, then `/web-modernize-temp:status` to see what's next
