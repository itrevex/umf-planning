# Stage 2: production and switch-over

Starts only when stage 1's exit criteria are met. Builds on [../cutover-plan.md](../cutover-plan.md) (freeze,
re-import, switch; D24).

## A. Build

- [ ] `platform` and `backend` for production from the same modules: deletion protection, two zones, 14 days' backups
- [ ] Certificate for `backend.umfapp.com` and `api.umfapp.com` in advance; test through `api.umfapp.com`
- [ ] `umf-prod/backend/runtime`: **the same `JWT_SECRET` as today** (sessions survive), **new** Airtel, Africa's Talking,
      Firebase and callback values where the provider allows (the old ones lived in `.env` files and CI). If the old
      secrets may have been seen, use a new `JWT_SECRET` too and accept that everyone signs in again
- [ ] Database passwords are new, generated into Secrets Manager
- [ ] Payments and notifications stay `console` until the switch
- [ ] Alarms reach a named person

## B. Move the data (rehearse until boring)

The old database is only read. It is PostgreSQL 18.3; use 18 on the new side.

1. Snapshot the old database; restore it to a temporary instance inside the new private network (no link between the two
   networks, no load on production).
2. Run the import from it into the new database. It rolls back if counts or money totals differ.
3. Compare old and new answers on the same snapshot; run the jobs on both; give UMF the differences (A30, A31).
4. Record the time taken: it sets the maintenance window.
5. Delete the temporary instance.

## C. Move the photos

1. Copy `umf-mobile` (and anything in `umf-mobile-prod`) to the new private bucket, keeping the same keys. This can run
   days ahead while the old app keeps working.
2. On the day, copy only what is new.
3. Rewrite stored photo links during the import to the new bucket; check that a sample of old photos opens, and count
   links that point nowhere.
4. Confirm which bucket production writes to today (`umf-mobile` by the stored links).

## D. Before the date

- [ ] Jobs server's crontab read once, for lines added by hand
- [ ] Old Terraform no longer manages the `backend.umfapp.com` record (remove it from that state), so a later apply or
      destroy cannot undo the switch
- [ ] Airtel and Africa's Talking: confirm the callback addresses and that Airtel retries for longer than the window
- [ ] If providers allow-list our outgoing address, give them the new NAT address early
- [ ] Items in `cutover-plan.md`: role permissions, officer names, penalty differences, expiry job stays off, collection
      messages, disbursement code
- [ ] Rollback tried in staging

## E. The day

1. Announce. Stop writes on the old system: scale the API group to 0, **disable the jobs server's start schedule**.
2. Final snapshot; temporary instance; import; new photos; checks.
3. Create the admin; `check --deploy`; services up; `sync_schedules`; switch payments and notifications to `live`.
4. Smoke test through `api.umfapp.com` with read-only logins.
5. Point `backend.umfapp.com` at the new load balancer.
6. Watch errors, callbacks, queue and the first night's jobs.

## Rollback

Until the first payment, application or disbursement on the new system: point the name back, scale the old group up,
re-enable the old schedule. After that the databases differ; agree beforehand how long a rollback is allowed and who
reconciles by hand. Keep the old stack stopped but deployable for two weeks.
