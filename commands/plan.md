---
description: Generate plan.md — the phased migration playbook with a per-item checklist
argument-hint: [--refresh] [--strategy=strangler|big-bang]
---

Produce `./plan.md` from `migration.md` + the analysis artifacts. The plan is the playbook the team executes against; once approved, every `migrate-*` command checks off its row when it succeeds.

## Step 0 — Prerequisites

Read `./migration.md`. If missing → tell user to run `/web-modernize-temp:init`. Stop.
Read `./analysis/inventory.md` and `./analysis/risks.md`. If either missing → tell user to run `/web-modernize-temp:analyze`. Stop.

If `./plan.md` already exists:
- Without `--refresh`: tell the user the plan already exists and ask whether to `--refresh` (preserves checked rows) or back up and regenerate. Stop unless they confirm.
- With `--refresh`: read the existing plan, extract every checked `- [x]` row, regenerate the plan, then re-check those rows in the new plan for items that still appear in the inventory. List any rows that lost their check because the underlying file disappeared.

## Step 1 — Read the template

Read `${CLAUDE_PLUGIN_ROOT}/templates/plan.md.tmpl`. Substitute the `{{PLACEHOLDERS}}` from `migration.md`:

- `{{PROJECT_NAME}}`, `{{DATE}}` — header
- `{{SOURCE_UI}}`, `{{TARGET_UI}}`, `{{SOURCE_API}}`, `{{TARGET_API}}`, `{{SOURCE_DATA}}`, `{{TARGET_DATA}}`, `{{SOURCE_AUTH}}`, `{{TARGET_AUTH}}`, `{{SOURCE_BUILD}}`, `{{TARGET_BUILD}}` — summary table
- `{{STRATEGY}}` — from `migration.md` §8 (default strangler-fig). If `$ARGUMENTS` contains `--strategy=...`, that wins.
- `{{OUTPUT_LOCATION}}`, `{{HORIZON}}` — from §8

## Step 2 — Populate the phases

Use `analysis/inventory.md` to fill in real items. Apply this ordering:

- **Phase 2 — Low-risk leaf pages**: all pages with complexity ≤ 3 AND no auth requirement AND no dependencies on master pages yet to be migrated. Sort by complexity ascending.
- **Phase 3 — Master pages / shared components**: master pages, user controls, JSP tag files, layout fragments referenced by ≥ 2 pages.
- **Phase 4 — Core business pages**: everything left in the page inventory. Sort by dependency order so a page is migrated only after the components it uses. Annotate `⚠ <risk>` for pages flagged in `analysis/risks.md`.
- **Phase 5 — API endpoints**: ONLY include this phase if `migration.md` §3 declares a non-`none` target API. If `none`, delete the entire Phase 5 section from the plan output and adjust phase numbering.

For Phase 0 and Phase 1, use the static checklist from the template — only customize the scaffold rows to mention the actual target stacks.

## Step 3 — Risk register

For every entry in `analysis/risks.md`, add a row to the Risk register table in the plan. Assign R1, R2, R3 IDs sequentially. Owner is left blank for the team to fill in.

## Step 4 — Verification gates

Use the gate templates from the plan skeleton. Where verification commands run external tools (Playwright, vitest, etc.) reference the framework declared in `migration.md` §6.

## Step 5 — Plan-mode review BEFORE writing

Enter plan mode. Present the proposed plan summary to the user:
- Number of phases (with API phase included or skipped)
- Counts per phase
- Top three risks
- Estimated breadth (X pages + Y controllers + Z components)

Wait for explicit approval. Only after approval, write the file with the Write tool to `./plan.md`.

## Step 6 — Final report

Print:
- Path to the generated plan
- Reminder: `plan.md` is your source of truth; every `migrate-*` command checks off its row on success
- Next step: `/web-modernize-temp:scaffold`
