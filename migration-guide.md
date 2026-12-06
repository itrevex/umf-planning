# Moving from the old apps to umf-backend-app

Old: `umf-backend` (Flask) and `umf-backend-jobs` (cron). New: `umf-backend-app` (Django, Celery).
The data moves by a one-off import into a **new** database (D24). The old database is only read.

> Written from the code, scripts and pipelines. Neither procedure has been run end to end as written.
> Part A can be done now (except the dashboard, see UAT section 0). **Part B is not ready**, see B0.

---

## Part A: Local

### A1. Before you start

- PostgreSQL running (no Redis, see D25); `uv` installed; `psql` and `pg_dump` at least as new as the server.
- Pick the source database:
  - `umf_contract`: sanitized. **Recommended.** Create with `make contract-db`.
  - `umf`: appears to hold real customer data. If you use it, keep `PAYMENTS_BACKEND` and `NOTIFICATIONS_BACKEND` as `console` (the local defaults).

### A2. Stop the old apps

Stop Flask and any job scripts pointing at the source database, so nothing writes during the import.

### A3. Import

```bash
cd umf-backend-app
uv sync
# destroys umf_app if it exists
PGHOST=localhost PGUSER=postgres CONFIRM_PURGE=umf_app scripts/reset_and_import.sh umf_contract umf_app
uv run python manage.py createsuperuser
```

Read the report. The import rolls back if counts, money totals, times or officers differ.

### A4. Start the new app

Set `JWT_SECRET` to the same value your local Flask uses (so logins survive) and `CALLBACK_SHARED_SECRET` to any value. Then, each in its own terminal:

```bash
uv run python manage.py runserver 5001
uv run python manage.py sync_schedules && uv run celery -A config beat -l info
```

Locally there is no queue or worker: beat runs each job itself, at 22:00 to 22:20 UTC if left running.

### A5. Point the clients at it

| Client    | File                            | Setting                                                                                    |
| --------- | ------------------------------- | ------------------------------------------------------------------------------------------ |
| Dashboard | `umf-dashboard/development.env` | `GATSBY_APP_SERVER=http://localhost:5001/graphql`, `GATSBY_BASE_URL=http://localhost:5001` |
| Mobile    | `umf_mobile/.env`               | `API_BASE_URL=http://localhost:5001`, then on Android `adb reverse tcp:5001 tcp:5001`      |

### A6. Verify

Run [uat-local.md](uat-local.md).

### A7. Go back

Stop the Django processes, restore the two client env files, start Flask on its old database. Nothing in the old database changed.

---

## Part B: Production

### B0. Must be fixed or built first

- [x] **CORS** for the dashboard origins (`CORS_ALLOWED_ORIGINS`; localhost only in local settings).
- [ ] **Static files.** The image runs `uvicorn` with `DEBUG` off and nothing serves static files, so `/admin/` would be unstyled. Add WhiteNoise (and `collectstatic` in the image) or serve them from the proxy.
- [ ] **Git remote** for `umf-backend-app`, then CI (tests, `pip-audit`).
- [ ] **`/stream`** items in [roadmap.md](roadmap.md), in particular the restart time limit.
- [ ] **Deploy pipeline** for three processes from one image: web, worker, and exactly **one** beat. An SQS queue with a dead-letter queue, logging, alerting for a job that did not run.
- [ ] **Who else reads the old database?** The planning notes mention an `umf-dbt` repository and a `dbt` schema (R15). Table names and the database change, so anything reading it will break or go stale.
- [ ] Answers to [questions-for-umf.md](questions-for-umf.md).
- [ ] [uat-local.md](uat-local.md) passed.

### B1. Configuration

Required (the app refuses to start without them): `JWT_SECRET`, `SECRET_KEY`, `AFRICA_IS_TALKING_API_KEY`, `CALLBACK_SHARED_SECRET`, `AIRTEL_API_CLIENT_ID`, `AIRTEL_API_SECRET_KEY`, `AIRTEL_ENCRYPTED_PIN`, `DB_HOST`, `DB_USER`, `DB_PASSWORD`, and `FIREBASE_CREDENTIALS_B64` (or `_JSON` / `_PATH`).

Not checked at startup, but needed:

| Variable                                                              | Why                                                                                        |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `DJANGO_SETTINGS_MODULE=config.settings.prod`                         | already set in the image                                                                   |
| `ALLOWED_HOSTS`                                                       | empty means every request is refused. Check what Host the load balancer health check sends |
| `DB_NAME`, `DB_PORT`                                                  | defaults are `umf_app`, `5432`                                                             |
| `CELERY_BROKER_URL`, `CELERY_TASK_QUEUE_NAME`, `CELERY_SQS_QUEUE_URL` | `sqs://`, the queue's name and URL (D25)                                                   |
| `AIRTEL_API_BASE_URL`                                                 | **defaults to the Airtel UAT host**; set the production one                                |
| `AWS_S3_BUCKET_NAME`, `AWS_BUCKET_REGION_NAME`, AWS credentials       | photo uploads                                                                              |
| `SMTP_SERVER`, `SMTP_PORT`, `SENDER_EMAIL`, `SENDER_PASSWORD`         | email is silently not sent without them                                                    |
| `SENTRY_DSN`, `TRUSTED_PROXY_COUNT`                                   | error reporting, client IP for rate limits                                                 |
| `MTN_ENABLED=false`                                                   | MTN is off                                                                                 |

- `JWT_SECRET` **must equal** the Flask production value, or everyone is logged out.
- Business values (interest, fees, minimum, penalties, job times) are no longer env variables. Check them in admin against the real production values: interest 0.105, fixed fee 6,000, minimum 100,000.

### B2. Rehearse in staging

> **Production settings default to `live`.** On staging set `PAYMENTS_BACKEND=console` and `NOTIFICATIONS_BACKEND=console`
> before starting anything, or a copy of production data can send real money and real SMS. Use a separate S3 bucket.

1. Restore a recent production backup as a scratch database, e.g. `umf_prod_copy`.
2. From a machine that can reach the database server and has the repo, `uv` and the PostgreSQL client tools (the app image has no `psql`), set **both** groups of variables to the same server. The import tools read `PG*`; the migrate step reads `DB_*` and otherwise uses `localhost`:
   ```bash
   export PGHOST=<host> PGUSER=<user> PGPASSWORD=<password>
   export DB_HOST=$PGHOST DB_USER=$PGUSER DB_PASSWORD=$PGPASSWORD
   time CONFIRM_PURGE=umf_app_staging scripts/reset_and_import.sh umf_prod_copy umf_app_staging
   ```
   The database user needs permission to create and drop databases. Old and new databases must be on the same server.
3. Record the import time (it sets the maintenance window) and read the loans left out.
4. Compare the new app with the old on the same copy, run the six jobs on both, and give UMF the real penalty differences.
5. Click through the dashboard and mobile app against staging.
6. Rehearse the rollback.

### B3. Days before

- [ ] **Keep the same API hostname** and switch what is behind it (load balancer or proxy). Installed mobile apps then need no release, and provider callback URLs do not change. If the hostname must change, plan an app release and new callback URLs at Airtel and Africa's Talking.
- [ ] Confirm the dashboard origins, TLS and health check (`/healthcheck`, port 8000) on the new target.
- [ ] Freeze merges to `umf-backend` `master` and `umf-backend-jobs` `main`: both deploy on push, and a jobs deploy re-adds the cron lines.
- [ ] Pick a window **away from 22:00 to 22:20 UTC** (01:00 to 01:20 Kampala), when jobs run.
- [ ] Confirm Airtel and Africa's Talking retry callbacks for longer than the window.
- [ ] Decide which jobs are on. Expiry stays **off** (turning it on expires every open application older than 7 days at once). Collection alerts will send real SMS.
- [ ] Name who is on hand and who decides on rollback.

### B4. Cutover day

1. Announce the window.
2. **Disable the old jobs first:** on the jobs host save `crontab -l` to a file, then remove the job lines. Check no job container is running.
3. **Stop the old web app's writes** (maintenance page or scale to zero).
4. **Back up** the old database (RDS snapshot). Note counts and totals for loans, payments, collections, borrowers.
5. **Import**, with the variables from B2:
   ```bash
   CONFIRM_PURGE=<new_db> scripts/reset_and_import.sh <old_db> <new_db>
   ```
   Check `<new_db>` is not the old database: it is dropped. If the import rolls back, read why; the old system is untouched.
6. Start **web** only. Then, inside the app container:
   ```bash
   python manage.py check --deploy
   python manage.py createsuperuser
   ```
7. Set configuration values and job switches in admin. A re-import wipes these and the superuser, so redo them if you import again.
8. Smoke test before opening: `/healthcheck`, a lender login (dashboard list, one loan, one report), a borrower login (profile, quote). Compare totals with step 4.
9. Start the **worker**, run `python manage.py sync_schedules`, start **one beat**.
10. **Switch traffic** to the new app.
11. Watch logs and Sentry. Confirm the first real callback is credited once.

### B5. Rollback

- **Before the first payment, disbursement or application on the new system:** switch traffic back, restart Flask, restore the saved crontab. Stop Django's beat and worker first.
- **After that** the databases differ. Anything written on the new side must be re-entered by hand; there is no reverse import. Prefer fixing forward.
- Never run both systems' jobs, or both apps taking writes, at the same time.

### B6. Afterwards

- [ ] Next morning: all enabled jobs ran once, with sensible counts
- [ ] Keep the old database read only and the old app deployable for an agreed period
- [ ] Rotate `JWT_SECRET` later, off-peak, if wanted
- [ ] After the stable period: archive `umf-backend-jobs` and `umf-backend`, retire the jobs host
