# web-modernize-temp

A Claude Code plugin that migrates legacy web applications to modern frontends and APIs — one page at a time, driven by a config file and a generated playbook.

> **One-line value prop:** Edit `migration.md`, run a sequence of slash commands, watch your legacy WebForms / JSP / Spring MVC / classic ASP / (any legacy web framework) app become a modern React / Angular / Vue codebase with an optional modern API alongside.

---

## When to use this plugin

Use it when:
- You have a legacy web application — **any** framework — that needs to move to a modern stack.
- You want a **strangler-fig** approach: legacy and modernized running side-by-side, cutting over route-by-route.
- You want every translation to leave a **parity note** and a **checklist row** so progress is visible and reversible.
- You have many teams doing similar migrations and want **one repeatable workflow** instead of bespoke artisanal rewrites.

Don't use it for:
- Brand-new applications (there's nothing to migrate).
- Pure backend rewrites without a web UI (use the official `code-modernization` plugin instead).
- Big-bang rewrites where you intend to throw away everything in one shot (this plugin can do it, but the workflow's value is in incremental migration).

### How this differs from the official `code-modernization` plugin

| | `code-modernization` (official) | `web-modernize-temp` (this) |
|---|---|---|
| Scope | Generic monoliths, COBOL, legacy Java/.NET | Web applications specifically |
| Granularity | Phase-level (assess → reimagine → transform) | Page-level / controller-level / component-level |
| Config | Open-ended Modernization Brief | Structured `migration.md` form with target stack declared up front |
| Audience | Architects driving a transformation | Engineering teams executing a playbook |
| Output orientation | Single transformation report | Long-running checklist in `plan.md` mutated by each command |

You can use both. They're complementary.

---

## Quick start

```bash
# 1. Add the marketplace (one-time, per user)
/plugin marketplace add balaji-hari/web-moderinize-temp

# 2. Install the plugin
/plugin install web-modernize-temp@web-modernize-temp

# 3. From your legacy project root
/web-modernize-temp:init

# 4. Edit the generated migration.md — fill in target stack, DB, auth, constraints
#    (~10 minutes; takes longer the larger the team)

# 5. Inventory the legacy code
/web-modernize-temp:analyze

# 6. Generate the migration playbook
/web-modernize-temp:plan

# 7. Bootstrap the target project(s)
/web-modernize-temp:scaffold

# 8. Handle cross-cutting concerns
/web-modernize-temp:migrate-auth
/web-modernize-temp:migrate-db

# 9. Iterate page-by-page (and controller-by-controller if you have an API target)
/web-modernize-temp:migrate-page src/legacy/About.aspx
/web-modernize-temp:verify src/legacy/About.aspx
/web-modernize-temp:status                          # check progress anytime

# 10. Repeat (9) until plan.md is fully checked
```

---

## Command flow

```mermaid
flowchart TD
    A[/web-modernize-temp:init/] --> B[Edit migration.md by hand]
    B --> C[/web-modernize-temp:analyze/]
    C --> D[/web-modernize-temp:plan/]
    D --> E[/web-modernize-temp:scaffold/]
    E --> F[/web-modernize-temp:migrate-auth/]
    E --> G[/web-modernize-temp:migrate-db/]
    F --> H[Loop]
    G --> H[Loop]
    H --> I[/web-modernize-temp:migrate-page/]
    H --> J[/web-modernize-temp:migrate-component/]
    H --> K[/web-modernize-temp:migrate-api/]
    I --> L[/web-modernize-temp:verify/]
    J --> L
    K --> L
    L --> H
    H -->|all rows checked| M[Cutover]
    style M fill:#9f9,color:#000
```

`/web-modernize-temp:status` can be run at any point — it's read-only.

---

## The eleven commands

| Command | What it does |
|---|---|
| `/web-modernize-temp:init` | Drop `migration.md` template into your repo. |
| `/web-modernize-temp:analyze` | Detect source framework; inventory pages, controllers, data access, auth, risks. |
| `/web-modernize-temp:plan` | Generate `plan.md` — the phased migration playbook. Plan-mode review before writing. |
| `/web-modernize-temp:scaffold` | Bootstrap `modernized/web/` and (if API in scope) `modernized/api/` using canonical scaffolders. |
| `/web-modernize-temp:migrate-auth` | Translate the legacy auth model to the target auth stack. |
| `/web-modernize-temp:migrate-db` | Map legacy data access to the target ORM; produce entities, repos, parity notes. |
| `/web-modernize-temp:migrate-page <path>` | Translate one legacy page → idiomatic target component. |
| `/web-modernize-temp:migrate-component <path>` | Translate a shared partial / user control / tag file / layout fragment. |
| `/web-modernize-temp:migrate-api <path>` | Translate one legacy controller / handler / servlet → modern handler + DTOs + OpenAPI. |
| `/web-modernize-temp:verify [unit]` | Parity tests for the most recently migrated unit (or a specific one). |
| `/web-modernize-temp:status` | Read-only progress dashboard from `plan.md` checkboxes. |

Every command runs a prerequisite check first. If you skip a step, the next command will tell you which one to run.

---

## Configuration: `migration.md` (not `CLAUDE.md`)

The plugin uses a dedicated `migration.md` file rather than `CLAUDE.md`. Why:

1. **`CLAUDE.md` auto-loads into every prompt** — bloating unrelated conversations with migration config.
2. **Many teams already have a `CLAUDE.md`** — overwriting it is hostile.
3. **Lifecycle mismatch** — `migration.md` exists only during the migration; `CLAUDE.md` is permanent.
4. **Separation of concerns** — `CLAUDE.md` = "how Claude behaves here always"; `migration.md` = "config for this specific workflow".

The template has **ten sections**:

| § | Section | What you fill in |
|---|---|---|
| 1 | Project overview | Name, description, users, why-now |
| 2 | Source (legacy) stack | Framework name, language/runtime, build tool, server, source root, LoC |
| 3 | Target stack | Target UI + meta-framework + component library + state mgmt + target API framework |
| 4 | Database & data access | Engine, keep-or-migrate, current pattern, target ORM, stored-proc usage |
| 5 | Auth & authorization | Current model, target model, roles, SSO, MFA |
| 6 | Build, test, deploy | Build tool, test frameworks, deploy target, CI/CD |
| 7 | Other tools & integrations | Logging, jobs, email, storage, external APIs, caching |
| 8 | Migration strategy | Strangler-fig / big-bang / parallel, output location, horizon |
| 9 | Constraints & non-goals | URL preservation, schema freeze, must-keep features, accessibility, compliance |
| 10 | Notes & open questions | Anything still being debated |

Fields you don't know yet can be left as `auto-detect` (for source framework) or `none` (for tiers you're not changing). Be honest about constraints in §9 — every `migrate-*` command reads it before making changes.

---

## Supported source frameworks

**Any.** The plugin is framework-agnostic by design. Declare your source stack in `migration.md` §2 (free text), and Claude uses its general knowledge of that framework to drive translation. Common cases that work well out of the box:

- ASP.NET WebForms (`.aspx`)
- ASP.NET MVC (legacy `System.Web.Mvc`)
- Classic ASP (VBScript)
- JSP + Struts 1 / 2
- Spring MVC (XML or Java config, legacy)
- JSF
- PHP — CodeIgniter, Smarty, raw
- Rails 4 / 5
- Django 1.x
- ColdFusion
- Symfony 1.x
- … and any other framework Claude has working knowledge of

If your source framework is exotic, write a clear description in `migration.md` §2 and the analysis and translation will still work — they'll just lean more on the parity note for traceability.

---

## Supported target stacks

| Tier | Common targets |
|---|---|
| Frontend | React (Vite, Next.js, Remix), Angular, Vue (Vite, Nuxt), Svelte (SvelteKit) |
| Component library | MUI, shadcn/ui, Ant Design, PrimeNG, Vuetify, none |
| State | Redux Toolkit, Zustand, NgRx, Pinia, context-only |
| Styling | Tailwind, CSS Modules, styled-components, SCSS |
| API framework | Node+Express, NestJS, .NET 8 Web API, Spring Boot 3, FastAPI |
| ORM | EF Core, Prisma, TypeORM, Drizzle, Spring Data JPA, SQLAlchemy, raw SQL |
| Auth | NextAuth.js / Auth.js, ASP.NET Core Identity, Spring Security 6, FastAPI Users, Passport, Auth0, Entra ID, Okta |

If your target isn't listed, declare it in `migration.md` and the plugin will use Claude's general knowledge of that target. For scaffolding, you may be asked to supply the canonical scaffold command if it's not in the built-in list.

---

## How state is preserved

All state lives in files in your repo. Nothing is hidden.

| File | Owned by | Role |
|---|---|---|
| `migration.md` | you | Configuration — edit by hand |
| `analysis/inventory.md` | plugin | Inventory of legacy pages, controllers, data, auth — written by `/analyze` |
| `analysis/risks.md` | plugin | Risk surface — written by `/analyze` |
| `plan.md` | plugin | The playbook with checkboxes — written by `/plan`, checked off by `migrate-*` |
| `modernized/web/**`, `modernized/api/**` | plugin | The target code — written by `/scaffold` and `migrate-*` |
| `modernized/<side>/.parity/<unit>.md` | plugin | Per-unit parity notes — written by `migrate-*` |
| `analysis/verification/<unit>.md` | plugin | Per-unit verification reports — written by `/verify` |

Idempotency rules:
- `init` refuses to overwrite an existing `migration.md` without `--force`.
- `analyze` and `verify` always overwrite (re-derive cleanly).
- `plan` writes only if no `plan.md` exists; `--refresh` re-derives but preserves checked rows.
- `migrate-*` ask before overwriting an already-translated target file.

---

## Permissions recommendation

Add this to your project's `.claude/settings.local.json` (or the team-shared `.claude/settings.json`) to reduce permission prompts:

```json
{
  "permissions": {
    "allow": [
      "Read(./**)",
      "Write(./migration.md)",
      "Write(./plan.md)",
      "Write(./analysis/**)",
      "Write(./modernized/**)",
      "Edit(./modernized/**)",
      "Edit(./plan.md)",
      "Bash(npm:*)",
      "Bash(npx:*)",
      "Bash(dotnet:*)",
      "Bash(mvn:*)"
    ],
    "deny": [
      "Edit(./legacy/**)",
      "Write(./legacy/**)"
    ]
  }
}
```

The `deny` rules are recommended to prevent accidental changes to your legacy code. The plugin never edits legacy code — translations always go to `modernized/`.

---

## Customization

- **Override a command:** create `.claude/commands/<name>.md` in your project. Yours wins over the plugin's.
- **Add team-specific fingerprints:** drop reference files in `.claude/web-modernize-temp/` and reference them from your own override commands.
- **Hook lint/test after each migration:** add a `hooks.json` to `.claude/` that runs `npm run lint` on `Write|Edit` matching `modernized/**`.
- **Custom auth bridging:** edit `modernized/.parity/auth-bridge.md` (generated by `migrate-auth`) to document your team's chosen session-sharing strategy.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `/web-modernize-temp:*` commands don't appear in autocomplete | Plugin not installed for this session | `/plugin` to verify install; re-run `/plugin install web-modernize-temp@web-modernize-temp` |
| `analyze` can't find the source framework | Source root path wrong in `migration.md` §2 | Set the path explicitly; re-run `analyze` |
| `plan` keeps regenerating from scratch | Running `/plan` instead of `/plan --refresh` | Use `--refresh` to preserve checked rows |
| `scaffold` failed | Required toolchain (Node, .NET, JDK, Python) not installed | Install per `migration.md` §6; this plugin does not bundle runtimes |
| `migrate-page` asks about a partial that isn't migrated yet | The page depends on a shared component | Run `/web-modernize-temp:migrate-component <partial>` first |
| `verify` fails on a behavior the parity note claims is preserved | Translation drifted from contract | Re-run `migrate-page` with `--force`; the parity note's "Behaviors preserved" list is the contract |
| `migrate-api` says "no target API" | `migration.md` §3 has Target API framework = `none` | Edit §3 to set a target API, or skip API migration |

---

## Contributing & support

This plugin is maintained by Cognizant Internal Tools. Issues and pull requests welcome on the internal repo. Discussion in the `#claude-modernization` Slack channel.

Feature requests of particular interest:
- Additional canonical scaffold commands for less-common target stacks (post a PR adding to `commands/scaffold.md`)
- New parity-tester strategies for stacks not yet well-covered
- Big-bang migration mode (currently V2 roadmap)

---

## License

Apache-2.0. See `LICENSE`.
