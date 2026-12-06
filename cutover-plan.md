# Cutover plan: freeze, purge, re-import, switch

The infrastructure steps around this are in [infra/](infra/README.md).

Decision D24: no continuous sync. The import is a snapshot, so the old system must stop taking writes while the final copy is
taken. Everything before that is rehearsal.

## What exists

- `scripts/reset_and_import.sh <old_db> <new_db>` (needs `CONFIRM_PURGE=<new_db>`): drops, recreates and migrates the new
  database, then `scripts/import_legacy.sh`. The SQL copies every table keeping ids, converts passwords, rebuilds stage history
  and officers, and **rolls back if counts, money totals, times or officers differ**. The old database is only read.
- Golden recordings and callback cases from the old backend (`contract/`), and the schema guard that fails if the new GraphQL
  schema differs from the old one in any way.

## Rehearsal (repeat as often as needed)

1. Restore a recent production backup into a scratch database (`umf_prod_copy`); never point the new app at production data
   while testing.
2. `CONFIRM_PURGE=umf_app_staging scripts/reset_and_import.sh umf_prod_copy umf_app_staging`. Note how long it takes (about a minute
   for the sanitized copy; time it on the real size). Read the table report and the loans left out.
3. Run the new app against `umf_app_staging`. Compare **read-only** with the old app running on the same copy: the recorded
   dashboard and mobile queries (`contract/operations`) against both, field by field (the harness in `contract_tests` does this).
4. Run the daily jobs once on both copies and compare statuses and penalties (done on the sanitized copy: statuses identical,
   penalties differ only for the two intended corrections in A30/A31; repeat on the real data and give UMF the real numbers).
5. Click through the dashboard and the mobile app against the staging backend.

## Decisions and checks needed before the date

| Item | Where |
|---|---|
| Which production roles hold `modify_forms`, `create_form`, `create_lender`, `delete_role`, `view_dashboard` (new checks) | A27, A32, A33 |
| The dashboard asks for a one-time code (`requestLenderOtp`) before `disburseLoan`; tell UMF the old fixed code is gone | A32 |
| Compare officer names for a sample of real applications in both dashboards | A29 |
| Real number of loans and amount changed by the penalty corrections; UMF agrees | A30, A31 |
| Expiry job: leave off, or review `expirable_applications()` first (it would expire every open application older than 7 days at once) | A29 |
| Collection alerts will start sending for real: confirm the message list and the help line | A32 |
| MTN stays off; Airtel credentials, PIN and callback secret set; the callback URL given to Airtel and Africa's Talking points at the new host | A32, A33 |
| Secrets in AWS Secrets Manager, no `.env` (D29): the same `JWT_SECRET` in both systems so existing sessions survive (D8), `CALLBACK_SHARED_SECRET`, `SECRET_KEY`; `ALLOWED_HOSTS`, `TRUSTED_PROXY_COUNT` set by Terraform | [infra/target.md](infra/target.md#secrets) |
| **Not built yet:** container image (never built), deploy pipeline, SQS queue and permissions (D25), logging, backups, a single Celery beat; infrastructure redesign (D26). The web process is `uvicorn`, as in the Dockerfile | Phase 3 work |
| A short, agreed maintenance window and who is on hand | |

## The day

1. Announce the window. Put the old app into maintenance (or scale it to zero): **no more writes**. Provider callbacks that arrive
   during the window will be retried by Airtel; make sure Airtel and Africa's Talking will retry for longer than the window.
2. Back up the old database. Note the row counts of loans, payments, collections, borrowers.
3. `CONFIRM_PURGE=<new db> scripts/reset_and_import.sh <old db> <new db>`. If the import rolls back, read why, fix, repeat (the old
   system is still frozen and untouched).
4. Create the first admin, run `manage.py check --deploy`, start web, Celery worker (reading the SQS queue) and **one** Celery beat, run `sync_schedules`.
5. Smoke test with real read-only logins: a lender (dashboard list, a loan, a report), a borrower (profile, quote). Compare a few
   totals with the old app's numbers from step 2.
6. Switch the dashboard and mobile app base URL (and the provider callback URLs). Watch logs and Sentry.
7. One-time codes, logouts and rate counts held in the old Redis are not carried over (D25): a token logged out on the old system works again until it expires, if the new app would otherwise accept it.
8. Keep the old database, read only, and the old app stopped but deployable.

## Rollback

Until the first payment or application is made on the new system, rollback is simply pointing back at the old app. After that the
two databases differ, so decide the window (for example 24 hours) in which rollback is acceptable, and what happens to what was
written on the new side (a manual list). Avoid rolling back after the first real payment.
