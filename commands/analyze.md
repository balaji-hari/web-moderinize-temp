---
description: Detect the source framework, inventory pages/controllers/data access, and surface migration risks
argument-hint: [source-root]
---

Analyze the legacy codebase declared in `migration.md` and produce the inventory and risk artifacts that `/web-modernize-temp:plan` will consume.

## Step 0 — Prerequisites

Read `./migration.md`. If missing:

> "No `migration.md` found. Run `/web-modernize-temp:init` first."

Stop.

Resolve the source root: if `$1` is supplied, use it; otherwise use `migration.md` §2 "Source code root" (default `./`).

## Step 1 — Source framework detection

Read `migration.md` §2. If the framework is a specific name (e.g., "ASP.NET WebForms 4.8") proceed to Step 2 using that.

If the framework is `auto-detect` or blank, spawn the **source-detector** subagent:

> "Fingerprint the legacy web framework at `<source-root>`. Look at file extensions, configuration files (`Web.config`, `pom.xml`, `composer.json`, `web.xml`, `struts-config.xml`, `global.asa`, etc.), directory layout, and characteristic markers. Return: (a) most likely framework with version, (b) confidence (low/medium/high), (c) the evidence, (d) any signs of multi-framework / mixed legacy."

Present the detection to the user and ask them to confirm. On confirmation, edit `migration.md` §2 to replace `auto-detect` with the resolved framework name. Do not proceed without confirmation.

## Step 2 — Inventory

Create the `analysis/` directory if needed. Then write `./analysis/inventory.md` with these sections:

### Pages / views
A markdown table: `Path | Kind | Lines | Layout/Master | Partials referenced | Auth-required? | Complexity-proxy (1-10) | Notes`. Sort by complexity ascending. Use Glob + Grep to find every page-equivalent in the source framework (`*.aspx`, `*.jsp`, `*.cshtml`, `*.asp`, `*.php`, `*.erb`, `*.xhtml`, etc. — whichever applies to the detected framework).

### Controllers / handlers / servlets
Table: `Path | Routes/Actions | HTTP verbs | View(s) returned | Data dependencies | Auth | Complexity`. Capture every server-side entry point regardless of dialect.

### Master pages / layouts / partials / shared components
Table: `Path | Used by (count) | Server controls? | Complexity`.

### Data access
Table: `File | Tables/entities touched | Pattern (raw SQL / ORM / DataSet / sproc-call) | Notes`. Where stored procedures exist, list them separately with a flag — proc-resident business logic is a recurring migration hazard.

### Authentication & authorization surfaces
Identify every place that gates access: login pages, role attributes (`[Authorize]`, `<security-constraint>`, `@PreAuthorize`), session-bag reads, custom filters/handlers.

### Configuration files
Path + role (e.g., `Web.config: connection strings + auth mode`, `applicationContext.xml: bean wiring`).

### Static assets
Counts: JS files, CSS files, images, fonts. Note any bundled legacy frameworks (jQuery, Bootstrap 3, Knockout, etc.) — they often need replacement, not migration.

## Step 3 — Risk surface

Write `./analysis/risks.md`. For each risk, include: short title, where it lives (file paths), why it's a risk, and a recommended mitigation.

Look for at least these risk classes (omit any that don't apply to the detected framework):

- Server state machinery (ViewState, Session bag, conversation scope)
- Custom server controls or tag libraries without modern equivalents
- Stored-procedure-resident business logic
- Inline SQL with string concatenation (SQL injection)
- Mixed presentation/logic (scriptlets, `<% %>` blocks, code-behind doing data work)
- Hardcoded URLs / framework-specific routing assumptions
- Authentication tied to the source framework (Forms auth, container-managed)
- Heavy use of jQuery / Knockout / Backbone in views (replacement candidates)
- Generated code (designer files, JSP precompiles) that hides intent
- Deprecated dependencies with no modern equivalent

End the file with a "Confidence & Gaps" section listing things you couldn't determine and what an SME should be asked.

## Step 4 — Report

Print a compact summary:
- Source framework (confirmed)
- Counts: pages, controllers, partials, data-access files, identified risks
- Top three risks by severity
- Next step: `/web-modernize-temp:plan`

Do NOT generate `plan.md` here — that's the next command's job.
