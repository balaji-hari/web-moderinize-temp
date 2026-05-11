---
description: Migrate one legacy controller / handler / servlet to a modern API endpoint with an OpenAPI snippet
argument-hint: <controller-path>
---

Translate a single legacy server-side entry point (`$1`) — controller, action, servlet, classic ASP page, route handler — to an idiomatic handler on the target API stack.

## Step 0 — Prerequisites

Read `./migration.md`, `./analysis/inventory.md`, `./plan.md`. If any missing, stop.

**API-target gate**: confirm `migration.md` §3 "Target API framework" is NOT `none`. If it is:

> "`migration.md` declares no target API. Skipping. Edit §3 if you want to add an API rewrite to scope."

Stop.

Confirm `$1` appears in the inventory under "Controllers / handlers / servlets". If not, ask before proceeding.

Confirm `./modernized/api/` exists. If not → `/web-modernize-temp:scaffold`. Stop.

## Step 1 — Gather context

Read:
- The legacy controller / handler / servlet at `$1`
- Any model / DTO classes it returns or accepts
- The view it renders (for view-returning controllers, e.g., legacy Spring MVC) — to understand what the modern API needs to return as JSON instead
- Any helper / service classes it depends on
- The data-access functions it invokes (per `analysis/inventory.md` data section)

## Step 2 — Plan

Enter plan mode. Present:
- HTTP routes / verbs this controller exposes today
- Target routes (preserve URL paths if §9 requires; otherwise propose RESTful redesign)
- Request/response DTOs in the target language
- Auth requirements (which roles, from §5)
- Data-access dependencies (must be migrated first; if missing, recommend running `/web-modernize-temp:migrate-db` on those entities)
- Any view-rendering logic that should become a frontend concern instead of an API concern
- OpenAPI snippet shape

Wait for approval.

## Step 3 — Delegate translation

Spawn the **api-translator** subagent:

> "Translate the legacy handler at `<legacy-path>` (source framework: `<framework>`, target API framework: `<target>`) to an idiomatic handler at `<target-path>` under `modernized/api/`. Routes: `<list>`. Auth: `<roles>`. Data access: use the already-migrated repository for `<entity>` at `<path>`. Constraints from migration.md §9: <list>. Produce: (a) the handler file, (b) request/response DTOs, (c) an OpenAPI snippet in `modernized/api/openapi/<route>.yaml`. Use current target-framework idioms — do NOT translate legacy structure 1:1."

## Step 4 — Contract test

Generate a contract test in the target framework's test layout (per `migration.md` §6). The test should:
- Issue a request matching one happy-path scenario from the legacy controller
- Assert the response shape matches the DTO
- Mock the data layer (don't hit a real DB in this command's smoke test)

The test exists to lock the contract — `/web-modernize-temp:verify` will add a behavioral parity test against the legacy.

## Step 5 — Parity note

Write `modernized/api/.parity/<controller-name>.md`:
- Routes & verbs mapping (legacy → target)
- DTO shape mapping (legacy fields → target fields)
- Auth model mapping (legacy attribute → target middleware/guard)
- Deliberate deviations (e.g., legacy returned HTML + form post; modern returns JSON)
- What was NOT migrated and why
- Frontend follow-ups (which pages now need to call this new endpoint instead of the legacy one)

## Step 6 — Update plan.md

Check the corresponding row in Phase 5.

## Step 7 — Report

Print files created, routes exposed, the OpenAPI snippet path, and the recommended next steps:
- `/web-modernize-temp:verify $1` for behavior parity
- `/web-modernize-temp:migrate-page <page>` for any frontend page that should now talk to this new endpoint (consult the parity note's frontend follow-ups)
