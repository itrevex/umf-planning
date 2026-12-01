# Scheduled Jobs: `umf-backend-jobs` → Celery

Decision: D13 in [decisions.md](decisions.md). The `umf-backend-jobs` repo is **retired**. Its six scripts become Celery tasks inside the Django app and call the same services the API uses, so there is one copy of each business rule.

## Why this is more than a copy-paste

`umf-backend-jobs` is ~1,050 lines of standalone scripts. They use raw `psycopg2` SQL against the shared DB and have their own config, logger, SMS client, and phone formatter (`libs/`). That means the loan-status, penalty, and expiry rules exist twice (once in Flask, once in SQL). Moving them into Django removes the duplicate rules and the duplicate config.

## Task inventory

| Current script | Lines | Schedule today (UTC, daily) | Celery task | Notes |
|---|---|---|---|---|
| `transition_loan_statuses.py` | 139 | **22:10** | `loans.tasks.transition_loan_statuses` | Statuses: disbursed, current, in_arrears, written_off, paid_in_full, disbursement_failed |
| `late_payment_penalty.py` | 101 | **22:00** | `loans.tasks.apply_late_payment_penalties` | See [penalty-and-cadence.md](penalty-and-cadence.md) |
| `collections_alert.py` | 383 | **22:15** | `payments.tasks.send_collection_alerts` | Largest script; sends SMS. Uses `libs/sms_service.py` |
| `reactivate_borrowers.py` | 72 | **22:05** | `borrowers.tasks.reactivate_borrowers` | Uses `TOTAL_COOL_OFF_DAYS` (30) |
| `expire_loan_applications.py` | 112 | **22:20** | `loan_applications.tasks.expire_loan_applications` | Uses `LOAN_APPLICATION_EXPIRY_DAYS` (7) |
| `auto_decline_submitted_for_dismissal.py` | 103 | **22:12** | `loan_applications.tasks.auto_decline_submitted_for_dismissal` | |

### Where the schedules came from (verified 2026-11-21)

- Source: the `crontab` lines written by `umf-backend-jobs/.github/workflows/main.yml` (deploy job), which installs them on an EC2 instance. AWS profile `umf`, region `eu-west-2`.
- **The README is wrong about the status transition.** It says 21:00 UTC (midnight EAT); the deployed cron is **22:10 UTC**. Use 22:10.
- Order matters and is part of the contract: penalty 22:00, reactivate 22:05, transition 22:10, auto-decline 22:12, collections alert 22:15, expire 22:20. Keep the same order and gaps (for example, penalties are calculated before statuses transition, and alerts go out after statuses are updated). Express it as config, see [configurations-app.md](configurations-app.md).
- Host: EC2 `umf-backend-jobs-v1` (t3.micro, running), ECR repo `umf-backend-jobs`. It carries the tag `StartInstance=SevenOclock` and is covered by AWS Quick Setup start/stop calendars (SSM). The deploy workflow also starts it. **Cron only runs while the instance is up**, so confirm the stop time is after 22:20 UTC, or jobs could be silently skipped today. Worth knowing before cutover, because Celery on a always-on host would run them regardless.
- No EventBridge schedules, Lambda functions, or ECS clusters exist for these jobs in `eu-west-2`. The only EventBridge rules are the EC2 start/stop calendar.
- Not verified: the live crontab on the instance (no SSH access used). A drift between the workflow and the instance is possible; check with `crontab -l` on the host before cutover.
- Also found: ECR repo `umf-dbt` and a `dbt` schema in the local DB. Something runs dbt against this database; it is another reader or writer to account for (R15).
- Existing tests: 3 files in `umf-backend-jobs/tests/` (collections alert, expiry, reactivation). Port them with the tasks.

## Rules for every task

1. A task is a thin wrapper: `@shared_task` → call a **service** function → log. No SQL, no business rules in `tasks.py`. Same layering as the API (D6).
2. **Idempotent.** Safe to run twice for the same day (the penalty job's UPDATE-then-INSERT with no unique constraint is the pattern to avoid).
3. **No overlap.** Each task takes a Postgres advisory lock (`apps/core/locks.py`, D25). A second copy that arrives while one is running does nothing. This matters because SQS may deliver a message twice.
4. **Fail loudly.** The old penalty job swallows every exception and rolls back the whole batch with only a log line. Tasks should raise, report to Sentry, and retry with backoff where it makes sense. Per-record failures (one SMS fails) should not abort the batch.
5. **Dates in UTC.** Schedules are UTC (`CELERY_TIMEZONE = "UTC"`), matching the current cron lines (22:00 to 22:20 UTC, which is 01:00 to 01:20 EAT). Convert to EAT only for display and SMS text.
6. Run with a single beat instance. Multiple beats double-fire tasks.

## Infrastructure

- **Broker:** Amazon SQS, one queue with a dead-letter queue (D25; replaces the Redis broker of D13). Locally and in tests there is no queue: tasks run in the calling process.
- **Schedule:** the default times above live in the configuration registry (reviewed in code), and the live schedule is editable via the configurations app with `django-celery-beat` (D18). Enable/disable per job is also configuration.
- **Result backend:** none. Task outcomes that matter (penalties, transitions) are already in the database.
- **Housekeeping:** `core.purge_expired` runs hourly and removes expired rate counters, revoked tokens, one-time codes and old stream events.
- **Repeat delivery:** the lock stops two copies running at once. A repeat *after* a run relies on the task being safe to repeat.
- **A crashed run is not retried.** `task_acks_late` is off (Celery's default), so the message is deleted from SQS before the job runs. If the worker dies midway, SQS does not resend it and the dead-letter queue never sees it. Collection reminders go out only on exact days relative to the due date, so the next day's run does not send the missed ones.
- **Rerun (built):** `manage.py send_collection_alerts --date YYYY-MM-DD` previews, `--send` sends. Reminders record the day and loan they were for, so a rerun on any later day skips those already recorded. The wording is as of the missed day, so a person reads it first. One sent but not yet recorded at the crash would repeat.
- **Needed before go-live:** an alert when a daily job does not *finish*.
- **Processes:** one `worker` and one `beat` container from the **same image** as the web app, different command. Two deployments, not two repos.
- **Observability:** Sentry Celery integration, task duration logs (replaces the `@timeit` decorator in `libs/logger.py`), and an alert if a daily task did not run.
- **Hosting:** decided in the infrastructure redesign (D26, Q6).

## Cutover: one writer per job

During the parallel-run period both the old cron jobs and Celery could write the same tables. For each job:

1. Port the task and run it against the **local** `umf` DB; diff results with the old script on the same data.
2. In staging, run the Celery task with writes **on** and the old cron **off** (never both).
3. In production, disable the old cron line and enable the Celery schedule in the same change. Keep the old script available for one release as a rollback.
4. When all six are switched and stable, archive `umf-backend-jobs`.

## Shared helpers to fold in

| `libs/` file | Becomes |
|---|---|
| `config.py` | Django settings (env-driven) |
| `conn.py` | Django ORM connection (no raw `psycopg2`) |
| `logger.py` | stdlib `logging` + Sentry |
| `sms_service.py`, `format_phone.py` | `apps/notifications` (shared with OTP SMS in the API) |
