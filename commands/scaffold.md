---
description: Create the target project skeleton(s) per migration.md — invokes upstream scaffolders, never hand-rolls a project
argument-hint: [--frontend-only | --api-only]
---

Bootstrap `./modernized/web/` and (if a target API is declared) `./modernized/api/` using each ecosystem's canonical scaffolder. Do NOT hand-roll a project layout — use the same tool a fresh developer would.

## Step 0 — Prerequisites

Read `./migration.md`. If missing → tell user to run `/web-modernize-temp:init`. Stop.
Read `./plan.md`. If missing → tell user to run `/web-modernize-temp:plan`. Stop.

Resolve the output location from `migration.md` §8 "Target output location" (default `./modernized/`).

## Step 1 — Confirm scope

Determine which sides to scaffold:
- If `--frontend-only` → only the web project
- If `--api-only` → only the API project
- Otherwise → both, but skip the API side if `migration.md` §3 "Target API framework" is `none`.

Confirm with the user the target stacks you're about to invoke (read from `migration.md` §3 and §6). Show the exact commands you intend to run. Wait for approval before running anything.

## Step 2 — Frontend scaffold

Pick the canonical scaffolder based on `migration.md` §3 Target UI framework + meta-framework. Examples (run with the flags that prevent interactive prompts):

| UI framework | Command |
|---|---|
| React + Vite | `npm create vite@latest modernized/web -- --template react-ts` |
| React + Next.js | `npx create-next-app@latest modernized/web --typescript --eslint --tailwind --app --no-experimental-app` |
| Angular | `npx -p @angular/cli ng new web --directory modernized/web --routing --style=scss --skip-git --skip-install=false` |
| Vue + Vite | `npm create vue@latest modernized/web -- --typescript --router --pinia --eslint` |
| Svelte (SvelteKit) | `npm create svelte@latest modernized/web` |

If the team's chosen framework isn't in this list, ask the user for the canonical scaffold command for their stack and use it.

After scaffolding:
- Install dependencies (`npm install` / `pnpm install` / `yarn`).
- Add a top-level `README.md` in `modernized/web/` pointing back to `migration.md` and `plan.md`.
- Add the component library declared in `migration.md` §3 if any (e.g., `npm i @mui/material @emotion/react @emotion/styled` for MUI, `npx shadcn@latest init` for shadcn).
- Add a state management library if declared.

## Step 3 — API scaffold (skip if §3 target API is "none")

| API framework | Command |
|---|---|
| Node + Express (TS) | `mkdir -p modernized/api && cd modernized/api && npm init -y && npm i express && npm i -D typescript @types/express @types/node tsx && npx tsc --init` (then write a minimal `src/index.ts`) |
| NestJS | `npx -p @nestjs/cli nest new modernized/api --skip-git --package-manager=npm` |
| .NET 8 Web API | `dotnet new webapi -o modernized/api --use-program-main` |
| Spring Boot 3 | `curl -L "https://start.spring.io/starter.zip?type=maven-project&language=java&bootVersion=3.2.0&groupId=com.example&artifactId=api&dependencies=web,security,data-jpa" -o api.zip && unzip api.zip -d modernized/api && rm api.zip` |
| FastAPI | `mkdir -p modernized/api && cd modernized/api && python -m venv .venv && source .venv/bin/activate && pip install fastapi[all]` (then write `main.py`) |

After scaffolding:
- Add a minimal health endpoint (`GET /health`).
- Wire up the ORM declared in `migration.md` §4 with a placeholder connection string referencing env vars (do NOT put real secrets).
- Add a top-level `README.md` pointing back to `migration.md`.

## Step 4 — Cross-cutting setup

- Reverse-proxy stub: write `modernized/dev-proxy.config.js` (or equivalent for the team's tooling) that routes `/legacy/*` to the legacy host and `/*` to the modernized web. Use the legacy server's port from `migration.md` §2.
- `.editorconfig`, `.prettierrc`, `.eslintrc` aligned with the team's `migration.md` §6 standards.
- CI starter file (`.github/workflows/ci.yml` or equivalent) that runs lint + unit tests against `modernized/`.

## Step 5 — Mark plan.md Phase 0 complete

Use the Edit tool to flip Phase 0 checkboxes in `plan.md` from `- [ ]` to `- [x]` for each item this command actually completed. Do NOT flip items that didn't run (e.g., API rows if `--frontend-only`).

## Step 6 — Report

Print:
- Paths created
- Commands run and their results
- Next step: `/web-modernize-temp:migrate-db` (if DB layer needs migration) or `/web-modernize-temp:migrate-auth`, then iterative page/component/API migrations
