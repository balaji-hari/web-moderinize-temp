---
description: Drop the migration.md config template into the current repo so the team can fill in target stack and constraints
argument-hint: [--force]
---

Initialize the `web-modernize-temp` workflow in this repository.

## Step 1 — Check for an existing config

Look for `./migration.md`.

- If it exists and `--force` was NOT passed: stop and tell the user:
  > "`migration.md` already exists. Re-run with `--force` to overwrite, or just edit the existing file."
- If it exists and `--force` WAS passed: back up the current file to `./migration.md.bak` before overwriting.

## Step 2 — Copy the template

Copy `${CLAUDE_PLUGIN_ROOT}/templates/migration.md.tmpl` to `./migration.md`:

!`cp "${CLAUDE_PLUGIN_ROOT}/templates/migration.md.tmpl" ./migration.md`

If the `cp` command fails (e.g., on Windows without a POSIX shell), fall back to reading the template with the Read tool and writing it with the Write tool.

## Step 3 — Offer to leave a breadcrumb in CLAUDE.md

If a `./CLAUDE.md` exists, ask the user:

> "Would you like me to append a one-line pointer to `CLAUDE.md` so future Claude sessions know there's an active migration? It would say: `> Active modernization in progress — see migration.md and plan.md.`"

If they say yes, append that line (idempotently — check it isn't already there).

If no `CLAUDE.md` exists, do nothing.

## Step 4 — Tell the user what's next

Print a short next-steps block:

> `migration.md` is ready. Fill it in (especially §2 source stack, §3 target stack, §8 strategy), then run:
>
> 1. `/web-modernize-temp:analyze` — inventory the legacy code and detect/confirm the source framework
> 2. `/web-modernize-temp:plan` — generate the phased migration playbook
> 3. `/web-modernize-temp:scaffold` — bootstrap the target project(s) in `./modernized/`
> 4. Iterate `/web-modernize-temp:migrate-page`, `/web-modernize-temp:migrate-api`, etc. until `plan.md` is fully checked.

Do NOT proceed beyond writing the template — the user owns the config.
