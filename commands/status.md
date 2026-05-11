---
description: Read-only progress dashboard parsed from plan.md checkboxes
argument-hint:
---

Print a compact summary of migration progress. Read-only — never mutates files.

## Step 0 — Prerequisites

Read `./plan.md`. If missing:

> "No `plan.md` found. Run `/web-modernize-temp:plan` first."

Stop.

## Step 1 — Parse checkboxes

Scan `plan.md` for `- [ ]` (unchecked) and `- [x]` (checked, case-insensitive) lines. Bucket them by the most recent `## Phase` heading.

## Step 2 — Compute counts

For each phase, count: done / total. Compute overall completion percentage.

## Step 3 — Identify next item

Find the first `- [ ]` row in the lowest-numbered phase that has all of its predecessor phases completed. That's the next thing to do.

If a row has a `deps:` annotation, verify those dependencies are checked elsewhere; if not, skip the row and continue.

## Step 4 — Identify blockers

Any row annotated with `⚠` that is still unchecked counts as a flagged risk item. List up to three.

## Step 5 — Print the dashboard

```
Migration status — <Project Name>
─────────────────────────────────
Phase 0  Foundation              5/5  ✓
Phase 1  Cross-cutting           3/5
Phase 2  Low-risk leaf pages     7/8
Phase 3  Master / shared         0/3
Phase 4  Core business pages     0/12
Phase 5  API endpoints           skipped (no target API)
Phase 6  Cutover & cleanup       0/6

Overall: 15/39 (38%)

Next:    /web-modernize-temp:migrate-page src/legacy/Contact.aspx
Risks:   ⚠ Checkout.aspx (ViewState-heavy)
         ⚠ Reports.aspx (server controls without modern equivalents)

Last verified: src/legacy/About.aspx (passed)
```

Do NOT modify any file. Just report.
