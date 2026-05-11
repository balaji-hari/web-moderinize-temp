---
description: Translate the legacy auth model (Forms, J2EE container, Spring Security, custom session, etc.) to the target stack declared in migration.md
argument-hint: [--dry-run]
---

Migrate authentication and authorization from the legacy stack to the target stack. This is a Phase-1 cross-cutting concern — do it before page-level migrations because most pages depend on it.

## Step 0 — Prerequisites

Read `./migration.md`, `./analysis/inventory.md`, `./analysis/risks.md`, `./plan.md`. If any missing, tell the user which command to run and stop.

Confirm `./modernized/` (or the path in `migration.md` §8) exists. If not → run `/web-modernize-temp:scaffold` first.

## Step 1 — Plan

Read `migration.md` §5 (auth current and target models). Read every auth surface enumerated in `analysis/inventory.md` "Authentication & authorization surfaces".

Enter plan mode and present:
- Current auth model — concretely, with code citations.
- Target auth model — concretely, with the chosen library/framework.
- Role / permission mapping table: legacy role → target role.
- Files you will create in `modernized/` (auth module, middleware/filters, login/logout pages, role-mapping config).
- Files in the legacy tree you will NOT touch (no destructive edits to legacy code in this step).
- Open questions for the user (e.g., are there roles that don't map 1:1? Should we keep cookie auth or switch to JWT? Where do user records live?)

Wait for approval before writing anything.

## Step 2 — Auth module

Generate the target auth module idiomatically for the chosen target. Common patterns:

| Target auth | Key files to produce |
|---|---|
| NextAuth.js / Auth.js | `app/api/auth/[...nextauth]/route.ts`, providers, session callback, `middleware.ts` |
| ASP.NET Core Identity | `Program.cs` wiring, `ApplicationDbContext`, `LoginModel`, role seeding migration |
| Spring Security 6 | `SecurityFilterChain` bean, `UserDetailsService`, login controller, role hierarchy |
| FastAPI Users | dependency on `fastapi-users`, user model, auth router include |
| Passport (Node) | strategy file, serialize/deserialize, route guards |

For each generated file, include a header comment linking back to the equivalent legacy file(s) so the team can trace decisions.

## Step 3 — Login / logout UI

Generate the login page in the target UI framework (per `migration.md` §3). Match the legacy login's field set (username/password, optional MFA prompt, "remember me", etc.) but use modern accessibility (proper labels, ARIA, focus states).

If the legacy app used Forms auth with a server control panel, do NOT recreate the server-control DOM — write the form idiomatically for the target framework.

## Step 4 — Role mapping

Write `modernized/web/src/auth/role-map.<ext>` (or equivalent for the target API) — a single file enumerating legacy role names → target role identifiers. This file becomes the seed for whatever role-store the target uses.

If the legacy app uses per-resource ACLs rather than flat roles, escalate this as a decision item — recommend a permission-grant table rather than role strings. Get user approval before generating the schema.

## Step 5 — Reverse-proxy / session bridging note

During the strangler-fig transition, both legacy and modern apps need to recognize the same user session. Write `modernized/.parity/auth-bridge.md` explaining the chosen bridging strategy (shared session cookie, central token validator, OAuth introspection, etc.).

## Step 6 — Update plan.md

Use Edit to check the "Authentication migrated" row in Phase 1.

## Step 7 — Report

Print files created, the role-mapping summary, the open items still awaiting team decisions, and the next recommended command (`/web-modernize-temp:migrate-db` if not already done, then `/web-modernize-temp:migrate-page` for the login route to test end-to-end).
