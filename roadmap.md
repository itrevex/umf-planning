# Roadmap

## Progress (updated 2026-11-21)

| Phase / slice | Plan | UAT | Status |
|---|---|---|---|
| 0 Freeze the contract | [plan](phase-0-plan.md) | [UAT](phase-0-uat.md) | ✅ done |
| 1 Skeleton | [plan](phase-1-plan.md) | [UAT](phase-1-uat.md) | ✅ done |
| 2a GraphQL foundation + users and auth (4/43 queries, 7/54 mutations) | [plan](phase-2a-plan.md) | [UAT](phase-2a-uat.md) | ✅ done |
| 2b forms and validations | not yet planned | | ⏳ next |
| 2c borrowers, businesses, photos (+ `reactivate_borrowers` task) | | | ⏳ |
| 2d loan applications and quotes (+ expiry, auto-decline tasks) | | | ⏳ |
| 2e loans, portfolio, penalties (+ status transition, penalty tasks) | | | ⏳ |
| 2f payments, callbacks, disbursement (+ collection alerts task) | | | ⏳ |
| 2g reports, app config, `/stream`, `/uploads`, `/reports/export` | | | ⏳ |
| 3 Parallel run and cutover | | | ⏳ |
| 4 Retire Flask and jobs; Django owns schema | | | ⏳ |
| 5 Penalty rule and weekly cadence | | | ⏳ |

Every decision I made while you were away is in [autonomous-decisions.md](autonomous-decisions.md) (A1 to A24).

Rough estimate: **7 to 11 weeks to parity** for one developer who knows the domain (the extra week or so is the Celery tasks and the security baseline), plus a parallel-run period before full cutover. The penalty and cadence work (Phase 5) is estimated separately: the quotation says 5 to 6 weeks, but that assumed adding it to Flask.

## Phase 0: Freeze the contract (next step)

**Focus now: make it work locally** (D15). Production connection, hosting, and the prod DB schema question are deferred.
- [ ] Dump the GraphQL SDL from `umf-backend` `master` (`3e3cc87`) **from code**, not from an endpoint (introspection is off in prod), and commit it as `contract/schema.graphql`.
- [ ] Collect real queries and mutations used by `umf-dashboard` and `umf_mobile` (about 100, all pass the depth and root-field limits).
- [ ] Golden-test harness: request → recorded response, run against a seeded DB with the Flask app.
- [ ] Capture sample JWTs (claims, cookie behaviour) and payment callback payloads (MTN, Airtel, Africa's Talking), with the shared secret.
- [ ] Add `UAT_security_checks.md` as a runnable acceptance suite against both apps.
- [ ] Confirm the full route list, including the `add_url_rule` entries.
- [ ] Create a **throwaway copy** of the local `umf` DB for contract and reconciliation tests (D15). Decide seeding: copy of the local data (contains real data; sanitize) or fixtures.
- [ ] Record what each of the six jobs produces on that copy (row counts and values), as the baseline for Celery parity.
- [x] Job schedules found in `umf-backend-jobs/.github/workflows/main.yml` (all 22:00 to 22:20 UTC, EC2 `umf-backend-jobs-v1`); recorded in [celery-jobs.md](celery-jobs.md). Remaining: verify the live crontab on the host.

## Phase 1: Skeleton
- [ ] New repo `umf-backend-app` with settings split (base, local, prod), env config, required-variable check (security baseline), Sentry (off without DSN), Redis (removed by D25), and a non-root Docker image.
- [ ] Connect to the local `umf` DB via `DB_*` variables; Django-internal tables in the `django` schema. If that does not work cleanly, fall back to export from `umf` and import into a new Django-owned DB (D15, Q14), and prove the export/import is repeatable.
- [ ] `apps/configurations`: registry, DB overrides, audit trail, admin, `config.get(...)` (D18). Build it **before** the domain apps so they never read env for business values. Seed from the inventory in [configurations-app.md](configurations-app.md).
- [ ] Celery app, worker and beat entry points (with `django-celery-beat`, schedules from configuration), and a no-op scheduled task proving the wiring.
- [ ] `apps/core`: schema-aware base model, JWT middleware, error mapping, base mutations, authorization helpers, rate limiting, GraphQL depth and root-field limits.
- [ ] Unmanaged models for **all** tables via `inspectdb`. Verify that every table reads correctly (compare against the Alembic head `b3d5f7a9c1e2`).
- [ ] Django admin registered for every model. First visible win.
- [ ] CI: SDL diff, contract tests, `pip-audit`, and the authorization audit test (every resolver is protected or on the explicit public list).

## Phase 2: Port by domain (API and its Celery tasks together)
Each domain is done when its contract tests pass, query counts are acceptable, and its tasks match the baseline from Phase 0.
1. [ ] users / auth / OTP / permissions / lenders
2. [ ] forms / validations
3. [ ] borrowers / businesses / photos (task: `reactivate_borrowers`)
4. [ ] loan applications including quote generation (tasks: `expire_loan_applications`, `auto_decline_submitted_for_dismissal`)
5. [ ] loans / portfolio (tasks: `transition_loan_statuses`, `apply_late_payment_penalties` using `LegacyPenaltyRule`)
6. [ ] payments: collections, disbursements, callbacks with idempotency and shared secret (task: `send_collection_alerts`)
7. [ ] reports / export
8. [ ] app config, `/stream` (Postgres since D25), `/uploads`, health endpoints

## Phase 3: Parallel run and cutover
- [ ] Deploy Django web, Celery worker, and one Celery beat alongside Flask, behind a proxy.
- [ ] Jobs: for each, old cron **off** and Celery **on** in the same change (one writer per job).
- [ ] Cut over route by route: health, then callbacks, then `/graphql`. Repoint `umf-dashboard` and `umf_mobile` base URLs.
- [ ] Keep the **same `JWT_SECRET`** as Flask so users stay logged in; rotate it separately.
- [ ] Monitor Sentry, performance, and "daily task did not run" alerts. Rollback by proxy switch and re-enabling the old cron line.

## Phase 4: Retire Flask and the jobs repo; Django owns the schema
- [ ] Baseline Django migrations with fake-initial from Alembic head, freeze Alembic (D17).
- [ ] Archive `umf-backend-jobs` once all six tasks have run stably in production for an agreed period.
- [ ] Archive `umf-backend`. Merge or discard stale branches (note `penalty-calculations-docs` is unmerged; its content now lives in `planning/penalty-calculation-docs/`).

## Phase 5: Penalty rule and weekly cadence (D16)
The quotation is approved and all values are configurable (D18), so the build is not blocked. Answers to P2 to P9 are needed before the rule is switched on.
- [ ] Pure penalty calculator with unit tests from the PDF example and edge cases.
- [ ] `PrincipalArrearsRule` next to `LegacyPenaltyRule`, selected by configuration and effective date.
- [ ] Additive migrations (Django-owned) for explicit cadence and any penalty ledger changes.
- [ ] Weekly schedule generation (monthly = 4 weeks) in quotes; day-based inputs keep working.
- [ ] Reconciliation: run both rules on a copy of local data, explain every difference.
- [ ] UAT with finance, then staged rollout behind the flag.


## Update 2026-11-21

D21 to D23 changed the foundation: new managed models, SQL import, staff/client users, tests beside their apps. See [phase-2-rebuild-uat.md](phase-2-rebuild-uat.md). Slices 2b to 2g now build on the new models.

Slice 2b (forms and validations) done: [phase-2b-uat.md](phase-2b-uat.md). Next: 2c borrowers, businesses, photos.

Slice 2c (borrowers, businesses, photos, devices, push tokens, reactivation task) done: [phase-2c-uat.md](phase-2c-uat.md). Next: 2d loan applications and quotes.

## Tooling: pre-commit hooks (added 2026-11-21, done)

Part of the plan for every slice from now on, so no slice lands unchecked:

| Hook | When | What it stops |
|---|---|---|
| whitespace, end-of-file, YAML/JSON validity, merge-conflict markers | commit | noisy diffs, broken files |
| `detect-private-key`, no `.env` / dump / `.rdb` files, files over 1.5 MB | commit | secrets and real data entering the repo |
| `ruff check --fix` (pyflakes, pycodestyle, isort, bugbear, Django, pyupgrade, simplify) and `ruff format` | commit | lint errors, style drift |
| `makemigrations --check` when models, choices or permissions change | commit | a model change with no migration |
| full test suite with the 95% coverage gate | push | regressions, coverage dropping below 95% |

Setup: `uv run pre-commit install --install-hooks`. The recorded Flask contract (`contract/`) is excluded from rewriting.
Not yet added (decide later): CI that runs the same hooks on every pull request, and a `pip-audit` dependency scan.

Slice 2d (loan applications, quotes, staff workflow, expiry and auto-decline jobs) done: [phase-2d-uat.md](phase-2d-uat.md). Next: 2e loans, portfolio and penalties.

Slice 2e (loans, balances, penalties, the status and penalty jobs) done: [phase-2e-uat.md](phase-2e-uat.md). Next: 2f payments, callbacks, disbursement and the collection alert job.

Slice 2f (payments, callbacks, disbursement with a real one-time code, collection alerts) done: [phase-2f-uat.md](phase-2f-uat.md). All six daily jobs are ported. Next: 2g reports, portfolio, branch targets, holidays, `/stream`, uploads, remaining health checks.

Slice 2g (reports, portfolio, targets, holidays, staff and roles, node, /stream, uploads, health details) done: [phase-2g-uat.md](phase-2g-uat.md). **Phase 2 is complete: the whole GraphQL contract is implemented.** Next: Phase 3 (rehearsals on a real-data copy, missing live backends, deployment) and cutover: [cutover-plan.md](cutover-plan.md).

## Update 2026-12-01: no Redis, standardisation, infrastructure redesign

- **Done (D25):** Redis replaced by Postgres and SQS in `umf-backend-app`; jobs locked; `/stream` rewritten to work under `uvicorn`. 492 tests pass at 99% coverage with no Redis or Docker. Not yet committed when written.
- **Next (D26), before Phase 3 deployment:**
  1. [ ] Configuration loading and CI, following [standards-alignment.md](standards-alignment.md).
  2. [ ] Infrastructure redesign: SQS queue with dead-letter queue, task role permissions, web, worker and one beat, database sizing (R18, R19).
  3. [ ] Remaining standards gaps.

### `/stream`: what is left

Tested locally under `uvicorn`: an event published by another process arrives; a closed stream frees its slot; 20 viewers shared one database connection.

| Item | Detail | When |
|---|---|---|
| [x] CORS | Added; headers checked on `/stream` and `/graphql` under `uvicorn`. Not yet tried from the dashboard in a browser | Try in UAT |
| [x] Restarts hang | The Dockerfile now limits shutdown to 90 s; the container's stop timeout must be higher | Set in the redesign |
| [ ] Dashboard does not reconnect | `useServerSideMesages.tsx` closes the connection on any error, so updates stop until the page is reloaded | Before cutover (dashboard change) |
| [ ] Missed events | A reconnecting viewer gets only new events; nothing is replayed | Decide if it matters |
| [ ] Through the load balancer | Not tested: buffering and idle timeout (keep-alive every 15 s) | Staging |
| [ ] Load | Each viewer is one query a second, run one at a time per process. Not load-tested at `MAX_STREAMS` (200 per process) | Staging |
| [ ] Open access | `STREAM_REQUIRE_AUTH` is off, so anyone can see transaction ids and statuses and use up slots. Turning it on needs a dashboard change, because `EventSource` cannot send a bearer header | Decide |
| [ ] Mobile app | Its stream client has not been checked against the new app | Staging |

