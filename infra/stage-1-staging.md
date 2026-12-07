# Stage 1: staging

Staging is temporary: up while testing, destroyed afterwards (D32, [target.md](target.md#staging-exists-only-when-needed-d32)).

## A. Application changes (`umf-backend-app`)

Built and tested on 2026-12-01 (not yet committed):

- [x] Settings from the environment, then the `RUNTIME_CONFIG` secret; no `.env`
- [x] `/healthz` (no database) and `/readyz`; `/healthcheck` unchanged
- [x] The task's own address accepted in `ALLOWED_HOSTS`
- [x] Django admin's static files (WhiteNoise, collected in the image build)
- [x] `DB_SSLMODE` (set `require`)
- [x] JSON logs; Sentry started, with personal data removed
- [x] Private photos: links signed on the way out, `PHOTO_URL_EXPIRY` (default 1 hour)
- [x] `scripts/sanitize.sql` masks all personal data; recordings re-made
- [x] `ci.yml`: lint, migrations check, image build (**the image has not been built yet**; first push proves it)
- [x] Run locally with deployed settings: health checks, admin styling, GraphQL

Still to do:

- [ ] Tests in CI: put the masked database in a private bucket for CI to fetch (today they run only on commit and push)
- [x] `manage.py provision_app_db_user` (2026-12-06): creates or updates the restricted application user (rows only, no schema changes) and the monitoring user (`pg_monitor` only) from the foundation secrets, in one transaction, every deploy, before migrate. Default privileges cover tables the master creates later. 18 tests against a real local Postgres. **Not yet run on RDS**: if `GRANT pg_monitor` is refused there, the deploy log says so and nothing is changed
- [x] `deploy.yml` written 2026-12-06 (not yet run): builds the ARM64 image and pushes it on every push to `staging`; **if staging is up** it also registers task definitions, creates the database users, migrates (as the database owner), runs `sync_schedules`, rolls both services and smoke-tests. With staging down it only pushes the image. Helper: `scripts/ecs_run_task.sh`
- [ ] Import from a database on a **different server**, runnable as a one-off task with `psql` and `pg_dump` 18
- [ ] Alert when a daily job does not finish
- [x] `/stream` removed from the app, dashboard and mobile (D34)

## B. Terraform

- [x] `umf-app-iac` created and pushed (private): state bootstrap, `account` and `foundation` written; offline tests,
      TFLint, Checkov and CI pass. Infracost: about $6 a month fixed, plus GuardDuty and audit events by use
- [x] **Applied** (2026-12-06, `umf-sso` profile): state, `account`, `foundation` staging. `foundation staging plan` now shows `No changes.`
- [x] `platform` for staging written and tested offline (2026-12-06): network, database, queue, load balancer with WAF, cluster. Plan: 58 to add. Not applied yet; priced by Infracost at about $82 a month if left on
- [x] `backend` for staging written and tested offline (2026-12-06): web and worker services, roles, logs, the pipeline's deploy permissions; `env-up.sh` applies it after `platform`. Not planned against the account yet (needs the platform's new outputs applied first); Infracost $24 a month
- [ ] `observability` (Grafana)
- [ ] **Alarms for "the app cannot load its forms"** (2026-12-07; the mobile app is built from server-sent forms, so this is
      what clients feel first): ALB 5xx rate and "no healthy target" alarms; a metric filter on `/ecs/umf-<env>/backend-web`
      for errors on the `form` query; a latency alarm on `form`; all notifying an SNS topic that emails the team.
      App side (2026-12-07): `umf_mobile/src/utils/crashlytics.tsx` now reports to **Sentry (EU)**, tagged `kind` / `cause` /
      `form`, no personal data; it stays off until a `SENTRY_DSN` is set in the app's env files. To do (needs a Sentry
      account): create the project, put the DSN in `.env.staging` / `.env.production`, add alert rules (`cause:http_5xx`
      to the team at once; `cause:offline` as a daily count)
- [x] `env-up.sh` and `env-down.sh` for the platform; `env-down.sh staging --check` lists billable leftovers; both refuse production
- [x] `env-up.sh` now starts the deploy workflow after the stacks and waits for it (users, migrate, `sync_schedules`, roll, smoke test); `--no-deploy` skips it
- [x] Day-to-day helpers in `umf-app-iac/scripts` (2026-12-06): `restart_backend.sh` (check the new secret version against the app's start-up rules, move `LIVE`, restart; `--rollback`), `run_backend_command.sh` (one-off `manage.py` as a task, with its log), `backend_shell.sh` (ECS Exec), all asking first on production
- [ ] `env-up.sh` / `env-down.sh` as manual workflows too; daily "still running" check
- [x] Load the masked database into staging (2026-12-06, decision: PostgreSQL 18 client in the app image, ~40 MB; legacy dump as the source): `umf-backend-app/scripts/load_masked_db.sh` runs in the db-provision task (new task role reads only the seed bucket, staging only) and is started by `umf-app-iac/scripts/load_masked_data.sh`. **Not yet run**: needs the image rebuilt, a backend apply, and the masked dump uploaded to the seed bucket
- [ ] Put the masked database in the foundation bucket, and the task that loads it
- [x] `deploy.yml` skips the deploy when the environment is down (it asks ECS; the pipeline's ECS permission goes with the environment)
- [ ] The task role may read and write the photo bucket (signed links work only for what the role may read)
- [ ] Compliance tests (region, database private and encrypted, TLS, no public buckets), TFLint, Checkov; CI applies on the `staging` branch
- [ ] Price it with Infracost and compare with [target.md](target.md)

First bring-up: state → `foundation` (once) → fill the runtime secret and label it `LIVE` → push an image → `env-up.sh`
→ first admin. Later bring-ups are `env-up.sh` alone.

## C. Take over from the old staging

- [ ] Stop the old pipelines deploying staging (`umf-backend`: the `staging` branch jobs; `umf-dashboard`: staging deploys)
- [ ] Create `backend-test.umfapp.com` for the new load balancer (I4); the old record is deleted
- [ ] New app's `staging` branch deploys it
- [ ] Staging dashboard: bring its `staging` branch up to `master`; it deploys to `https://umf-loan-app.web.app`, which
      calls `backend-test.umfapp.com`. Set staging's `CORS_ALLOWED_ORIGINS` to that address

## D. Safety settings

The deployed settings **default to sending real SMS and moving real money**. Staging must set, in Terraform:

| Setting | Staging |
|---|---|
| `NOTIFICATIONS_BACKEND` | `console`, until a deliberate SMS test (codes then appear in the logs) |
| `PAYMENTS_BACKEND` | `console`; then `live` against Airtel's **test** host (`AIRTEL_API_BASE_URL`) with test credentials |
| Secrets | New ones, in `umf-staging/backend/runtime`. Nothing shared with production (`JWT_SECRET`, callback secret, keys) |
| Introspection | Off, as in production |

The deployed settings also refuse to start without Africa's Talking, Airtel and Firebase values: use test or dummy ones.

## E. Prove it (exit criteria)

- [ ] [../uat-local.md](../uat-local.md) repeated on staging, dashboard and a staging build of the mobile app
- [ ] Contract suite and callback cases pass against the staging address
- [ ] Every scheduled job runs through the real queue; a job run twice does nothing the second time; a failed message
      reaches the dead-letter queue and raises an alarm
- [ ] Photos upload and display; their links expire
- [ ] A deploy during use loses no requests; rolling back to the previous image works
- [ ] Database restore tried from a backup
- [ ] `env-down.sh` leaves nothing billable beyond `foundation`; `env-up.sh` then works again from nothing
- [ ] Load check (rate limits add database work)
- [ ] Penetration basics: [../security-baseline.md](../security-baseline.md), `/admin` closed from outside
