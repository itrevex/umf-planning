# UMF Backend: Django Rebuild Planning

This folder holds all context, decisions, and plans for replacing `umf-backend` (Flask) **and** `umf-backend-jobs` with one new Django application. All planning documents belong here.

## Goal

Build a **new Django app** that replaces the existing backends:

- `umf-dashboard` and `umf_mobile` connect to it instead of the Flask backend. They should need only a base-URL change, so the external contract must hold: same GraphQL schema and responses, same REST and callback endpoints, same JWT behaviour.
- It meets the **security baseline** already built into Flask `master` (see [security-baseline.md](security-baseline.md)).
- It uses the **same database**: locally the existing `umf` database on `localhost`, in production the existing production database, through the same `DB_*` variables (D15). **Local first:** production comes later, and if direct use of `umf` is not workable we export and import the data into a new database.
- The six scheduled jobs in `umf-backend-jobs` become **Celery tasks** (on Amazon SQS; no Redis, D25) in the same codebase (see [celery-jobs.md](celery-jobs.md)); that repo is retired.
- It is **cleaner and DRY**: fewer queries, shared building blocks, separation of concerns, easy-to-read code, and Django admin instead of Flask-Admin.
- UMF-decided values (pricing, sizing, penalties, collection alerts, job schedules) live in the database through a **configurations app**, not env variables (see [configurations-app.md](configurations-app.md)).
- After parity, it implements the approved **penalty rule and weekly cadence** (see [penalty-and-cadence.md](penalty-and-cadence.md)), with every value configurable.

The existing `umf-backend` and `umf-backend-jobs` code is **not modified**. They keep running in production until the Django app has proven parity and traffic is cut over.

## Contents

| File | Purpose |
|---|---|
| [decisions.md](decisions.md) | Log of decisions (D1 to D26) with rationale and status |
| [current-system.md](current-system.md) | Inventory of the Flask backend, the jobs repo, and the consumers |
| [target-architecture.md](target-architecture.md) | Django project structure, layering rules, Celery, DB connection |
| [security-baseline.md](security-baseline.md) | Security behaviours the new app must match, and cutover implications |
| [dashboard-second-factor.md](dashboard-second-factor.md) | Plan for authenticator-app sign-in on the dashboard (after cutover) |
| [configurations-app.md](configurations-app.md) | DB-backed configuration: what moves out of env, registry design, value inventory |
| [celery-jobs.md](celery-jobs.md) | Job-by-job plan for replacing `umf-backend-jobs` |
| [penalty-and-cadence.md](penalty-and-cadence.md) | New penalty rule and weekly cadence, gap analysis, open business questions |
| [penalty-calculation-docs/](penalty-calculation-docs/) | Source documents: handwritten rule (PDF) and the quotation |
| [autonomous-decisions.md](autonomous-decisions.md) | Every decision made without you, for review (A1 to A24) |
| `phase-N-plan.md`, `phase-N-uat.md` | Per-phase plan and ticked-off UAT record (phases 0, 1, 2a done) |
| [standards-alignment.md](standards-alignment.md) | Gaps against the `centenary` standard and the proposed order (D26) |
| [infra/](infra/README.md) | New infrastructure: current estate, design, staging, production switch-over, retiring the old |
| [roadmap.md](roadmap.md) | Phased plan from contract snapshot to retiring Flask and the jobs repo |
| [risks-and-open-questions.md](risks-and-open-questions.md) | Risks, mitigations, and unresolved questions |

## Sibling repos (context)

- `../umf-backend`: Flask backend, source of truth for behaviour. Baseline is `master` at `3e3cc87` (includes `security-hardening`).
- `../umf-backend-jobs`: scheduled jobs writing to the same DB. **To be retired** (D13).
- `../umf-dashboard`: web dashboard (GraphQL consumer, to be repointed)
- `../umf_mobile`: mobile app (GraphQL consumer, to be repointed)
- `../umf-iac`: infrastructure as code (current infrastructure; to be redesigned, D26)
- `../../centenary`: the reference for coding and infrastructure standards (D26)
- `../reports`: reporting spreadsheets

## Status

- **2026-11-14:** Planning started. Approach agreed in principle.
- **2026-11-21:** Scope widened: replaces the jobs repo too (Celery), security hardening and penalty docs folded in, DB connection model fixed. Decisions D12 to D17 added. Penalty docs copied in from the unmerged `penalty-calculations-docs` branch. No Django code exists yet. Next step: Phase 0, the contract snapshot, focused on getting the app running locally.
- **2026-11-21 (later):** Quotation confirmed approved. Repo named `umf-backend-app`, graphene-django confirmed. Job schedules recovered from the jobs repo workflow and AWS (all six run 22:00 to 22:20 UTC). Configurations app added (D18). Production connection deferred; local first, with export/import as the fallback.
- **2026-11-21 (build):** Phases 0, 1 and slice 2a built, tested (285 tests, 99.6% coverage) and UAT'd. Code is in `../umf-backend-app` (not committed or pushed). See the roadmap progress table.

- **2026-12-01:** Redis dropped for Postgres and SQS (D25). Standardising on `centenary`, with an infrastructure redesign (D26). Phase plans and UAT records describe the system as it was when written.
- **2026-12-06:** Dashboard second factor decided: authenticator app (TOTP), after the cutover. See `dashboard-second-factor.md`.
