---
description: Map legacy data access (ADO.NET / DataSets / JDBC / Hibernate / EF6 / raw SQL) to the target ORM/driver declared in migration.md
argument-hint: [--orm=ef-core|prisma|typeorm|drizzle|hibernate|sqlalchemy]
---

Translate the data-access layer from legacy patterns to the target ORM. Phase-1 cross-cutting work — most pages and APIs depend on this being in place.

## Step 0 — Prerequisites

Read `./migration.md`, `./analysis/inventory.md`, `./plan.md`. If any missing, tell the user and stop.

`--orm` overrides §4 "Target ORM / data layer" for this run only (does not edit migration.md).

## Step 1 — Inventory entities and access patterns

From `analysis/inventory.md` "Data access" section, extract every table/entity referenced. Build a working inventory:

| Entity | Legacy file(s) | Tables involved | Access pattern | Sproc-resident logic? |
|---|---|---|---|---|

Where stored procedures contain business logic, flag them. Generally each one becomes a decision: re-host the logic in code (preferred) or wrap the proc in the new ORM as an opaque callable (acceptable interim).

## Step 2 — Plan

Enter plan mode and present:
- Detected entities count and their target package/folder
- ORM chosen (with version)
- Repository / service layer pattern (Repository, Active Record, plain DAO, etc.)
- Connection-string strategy (env vars; no secrets in source)
- Migration strategy for the DB schema itself: **none** (same schema), **forward-only** (additive only), **breaking** (allowed by §4)
- Stored-procedure decisions (table)

Wait for explicit approval. Stop on `--dry-run`.

## Step 3 — Generate models

For each entity, create the idiomatic target model. Patterns:

| Target ORM | Generates |
|---|---|
| EF Core | `entities/*.cs` POCOs + `DbContext` + initial migration |
| Prisma | `prisma/schema.prisma` (introspect existing DB with `prisma db pull` if possible) |
| TypeORM | `entities/*.ts` decorated classes + datasource config |
| Drizzle | `db/schema.ts` table definitions + migrate config |
| Spring Data JPA | `@Entity` classes + `JpaRepository` interfaces |
| SQLAlchemy | `models.py` declarative classes |

Preserve legacy column types faithfully (no silent narrowing). Where the legacy schema uses framework-specific oddities (SQL Server `uniqueidentifier`, MS Access types, Oracle `NUMBER` without precision), generate a parity note in `modernized/.parity/db-types.md`.

## Step 4 — Repository / data-access layer

Generate one repository (or service) per entity with the minimal CRUD a future migrate-api command will need. Don't speculate — keep it tight; commands that need more will add it.

Critical: each repository file's header comment lists the **legacy files it replaces** (path:line). This is the trace future readers (and `/web-modernize-temp:verify`) will use.

## Step 5 — Connection wiring

Write the connection setup in the target app's bootstrap (e.g., `Program.cs` for .NET, `main.ts` for Nest, `db.ts` module for Express). Pull credentials from env vars only.

If `migration.md` §4 says "Keep same DB engine: yes", point the connection at the legacy database. Otherwise scaffold a migration plan separately (this command does NOT do DB-engine migrations — that's a manual data-engineering task; just generate the target ORM artifacts).

## Step 6 — Stored procedure mappings (optional)

For each sproc flagged as business-logic-heavy, write a stub `modernized/api/src/sprocs/<name>.<ext>` with:
- A wrapper that calls the proc (for now)
- A TODO listing the responsibilities to re-host in code later
- A reference back to the legacy file(s) that called it

## Step 7 — Smoke test

Where the target stack supports it without a real DB, generate a single read-test that exercises the connection: `SELECT 1` or equivalent, asserted in the target test framework. Don't try to write data — read-only is enough for foundation verification.

## Step 8 — Update plan.md

Check the "Database access layer migrated" row in Phase 1. List the entities migrated as sub-bullets if the team wants a record.

## Step 9 — Report

Print: entities generated, repositories created, sprocs flagged for future work, the location of the parity notes, and the next recommended command (`/web-modernize-temp:migrate-auth` if not done; otherwise `/web-modernize-temp:migrate-page` to start moving UI).
