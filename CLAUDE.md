# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A **Claude Code plugin**, not an application. The plugin is named `web-modernize-temp` and is distributed via a GitHub marketplace to Cognizant internal teams. It orchestrates the migration of legacy web applications (any framework) to modern frontends (React/Angular/Vue) and optionally modern APIs.

There is no build step. The plugin consists of markdown command files, markdown subagent files, JSON manifests, and markdown templates. Installation = `git clone` (by Claude Code's plugin manager). Editing = changing the markdown/JSON in place.

## Build / lint / test

Because the artifacts are markdown + JSON, "build" reduces to manifest validation and end-to-end dogfooding.

- **Validate the two JSON manifests parse cleanly:**
  ```bash
  node -e "JSON.parse(require('fs').readFileSync('.claude-plugin/plugin.json','utf8'))"
  node -e "JSON.parse(require('fs').readFileSync('.claude-plugin/marketplace.json','utf8'))"
  ```
- **Spot stray hosting references** when retargeting between Git hosts:
  ```
  Grep -rn "github\|dev.azure" .claude-plugin/ README.md
  ```
- **End-to-end dogfood test** (after pushing to the marketplace repo): in a separate Claude Code session on a sample legacy project, run `/plugin marketplace add balaji-hari/web-moderinize-temp` → `/plugin install web-modernize-temp@web-modernize-temp` and walk the happy path: `init → analyze → plan → scaffold → migrate-page → verify → status`. The detailed verification checklist lives in the approved plan file under `C:\Users\466736\.claude\plans\`.

No automated test framework — the plugin's correctness is judged by the behavior of Claude when invoking its commands against real legacy projects.

## Plugin architecture

The plugin is a workflow orchestrator. It does not contain framework intelligence — that lives in Claude's training and in the user's `migration.md`.

### Three-layer interaction model

```
   User
    │
    ▼
[ commands/*.md ]        slash commands the user invokes directly
    │                    (/web-modernize-temp:init, :analyze, :plan, :scaffold, :migrate-*, :verify, :status)
    │  prose-invokes
    ▼
[ agents/*.md ]          specialized subagents
    │                    (source-detector, ui-translator, api-translator, parity-tester)
    │  reads/writes
    ▼
[ user's repo files ]    migration.md, plan.md, analysis/**, modernized/**
```

Commands and agents communicate **only through files in the user's project**, not through hidden plugin state. This is deliberate: every step is auditable, git-diffable, and resumable.

### State files (in the user's repo, not this repo)

| File | Owner | Created by | Mutated by |
|---|---|---|---|
| `migration.md` | user | `/web-modernize-temp:init` (copies template) | user (manually) |
| `analysis/inventory.md` | plugin | `/analyze` | `/analyze` |
| `analysis/risks.md` | plugin | `/analyze` | `/analyze` |
| `plan.md` | plugin | `/plan` | every `migrate-*` (checkboxes); `/plan --refresh` |
| `modernized/web/**`, `modernized/api/**` | plugin | `/scaffold`, translators | `migrate-*` |
| `modernized/<side>/.parity/<unit>.md` | plugin | `migrate-page`, `migrate-component`, `migrate-api` | the relevant `migrate-*` |
| `analysis/verification/<unit>.md` | plugin | `/verify` | `/verify` |

### Command preamble protocol

Every command begins with prerequisite checks before doing any real work. The canonical list is in `templates/preamble.md`. When editing or adding a command:

1. Always Read `./migration.md` first; refuse with a clear "run /web-modernize-temp:init first" if missing.
2. Past-init commands additionally Read `./analysis/inventory.md`.
3. Past-planning commands additionally Read `./plan.md`.
4. `migrate-*` commands additionally confirm `./modernized/` exists.
5. `migrate-api` additionally gates on `migration.md` §3 having a non-`none` target API.

Keep `templates/preamble.md` in sync with the command files when these checks change.

## Critical design constraints

These constraints are load-bearing — violating them breaks the plugin's value proposition.

### Framework-agnostic by design

**Never hardcode a list of supported source frameworks.** The team writes their legacy framework in free text in `migration.md` §2 (e.g., "ASP.NET WebForms 4.8", "ColdFusion 11", "Symfony 1.x"). Claude uses its general training-time knowledge of that framework at translation time. The `source-detector` agent has *examples* of hallmark file patterns but is explicit about not being a closed list.

If you are tempted to add framework-specific branches to commands (`if framework == "WebForms"`), stop — that belongs in the agent's prose where Claude can apply judgement, not in command structure.

### `migration.md` (not `CLAUDE.md`) is the config file

The plugin uses a dedicated `migration.md` rather than relying on `CLAUDE.md` for project config. Four reasons that should be preserved if anyone proposes consolidating:
1. `CLAUDE.md` auto-loads into every prompt → bloats unrelated conversations.
2. Many teams already have a `CLAUDE.md`; overwriting it is hostile.
3. `migration.md` exists only during the migration; `CLAUDE.md` is permanent.
4. Separation of concerns.

### Subagent separation

Translator agents (`ui-translator`, `api-translator`) and the verification agent (`parity-tester`) are kept in separate files **specifically so translators do not grade their own work**. The `parity-tester` reads both legacy and modernized side-by-side and writes characterization tests; it must not be merged with the translators even though it would shorten the codebase.

### Strangler-fig output convention

Default output goes to `./modernized/web/` and (if API in scope) `./modernized/api/` as siblings to the legacy code in the same repo. This enables both stacks running side-by-side behind a dev proxy during cutover. Overridable via `migration.md` §8, but the default is load-bearing for the workflow's incrementalism.

## File conventions

- **Command frontmatter** is minimal: `description`, `argument-hint`. No `allowed-tools` or `model`. This mirrors the official `code-modernization` plugin's style.
- **Agent frontmatter** is `name`, `description` (with a "use PROACTIVELY when..." sentence so routing works), `tools` (narrowed — translators get `Read, Grep, Glob, Write, Edit`; detector gets `Read, Grep, Glob, Bash`; parity-tester gets `Read, Grep, Glob, Write` and is NOT allowed `Edit` so it cannot modify translations).
- **Command argument access**: `$1`, `$2` for positional, `$ARGUMENTS` for all. Flags are parsed by Claude from `$ARGUMENTS` — there is no flag parser.
- **Plugin variable**: `${CLAUDE_PLUGIN_ROOT}` resolves to the installed plugin directory; commands use it to read bundled templates (`${CLAUDE_PLUGIN_ROOT}/templates/migration.md.tmpl`).
- **Bash injection in commands**: backtick form `` !`command` ``. Used sparingly — most logic is prose for Claude to execute.

## Important parts of the README

The README is the user-facing entry point. When changing the plugin's public surface (command names, argument hints, workflow ordering, install commands), update both the relevant `commands/*.md` file AND the corresponding entries in:
- `README.md` "Quick start" code block (lines ~36–70)
- `README.md` "The eleven commands" table
- `README.md` "Command flow" Mermaid diagram
- `README.md` "How state is preserved" table

Drift between these surfaces is the most common doc bug.

## What this plugin is NOT

- Not a code generator — it does not produce migrations from scratch; it translates existing legacy code one unit at a time.
- Not a runtime — it does not execute the legacy or modernized apps; it only writes files and (in `scaffold`) invokes external scaffolders like `npm create vite` or `dotnet new webapi`.
- Not a competitor to the official `code-modernization` plugin — that one is generic monolith/COBOL/legacy-Java; this one is specifically web-focused and page-level granular. Both can coexist.
