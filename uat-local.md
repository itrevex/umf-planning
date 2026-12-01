# Local UAT: umf-backend-app

Tick `[x]` when it passes. If it fails, leave it unticked and add a row to the defect log at the bottom.

Tester: Isaac Date started: 01/12/2026 Commit tested: **1db51bc** (`git rev-parse --short HEAD`)

> Written from reading the code. The commands and steps have not been run end to end.

## 0. Known blocker

- [x] CORS is in place for `localhost:8000` to `8002`; section 4 (dashboard) can be run.

## 1. Setup

Use **sanitized data only** (`umf_contract`). The local `umf` database appears to hold real customer data.

- [x] PostgreSQL has `umf_contract` (if not: `make contract-db`)
- [x] Dependencies installed: `uv sync`
- [x] Every terminal that runs the app has these set:

```bash
export CALLBACK_SHARED_SECRET=local-uat-callback
export JWT_SECRET=local-uat-jwt-secret-0123456789abcdef
export PAYMENTS_BACKEND=console
```

- [x] Fresh database (**destroys `umf_app`**):
      `PGHOST=localhost PGUSER=postgres CONFIRM_PURGE=umf_app scripts/reset_and_import.sh umf_contract umf_app`
- [x] The import report shows no differences and does not roll back
- [x] Your own admin created: `uv run python manage.py createsuperuser` (username is a phone number, e.g. `256700888888`)
- [x] Web: `uv run python manage.py runserver 5001`
- [x] No queue or worker locally: tasks run in the process that calls them
- [x] Schedules: `uv run python manage.py sync_schedules` lists all six jobs
- [x] Beat (only one): `uv run celery -A config beat -l info`

SMS, push and email print in the terminal of the process that sent them. That is where you read one-time codes.

**Test accounts** (imported staff, password `contract-test-password`):

| Phone          | Roles                                      | Use for                   |
| -------------- | ------------------------------------------ | ------------------------- |
| `256710000003` | admin, team leader                         | most checks, disbursement |
| `256710000007` | digital relationship officers, team leader | a second officer          |

For permission and branch checks, create a user in admin with only `digital relationship officers` and one branch (that role has no `view_all_branches`).

Locked out while testing: `psql umf_app -c 'delete from core_counter; delete from users_loginblock'`

## 2. Automated checks

- [x] `make test-db` then `make test`: all pass, coverage at least 95%
- [x] `uv run pre-commit run --all-files` passes
- [x] With the server running: `uv run python -m contract_tests callbacks http://localhost:5001 --secret $CALLBACK_SHARED_SECRET` reports 0 failed
- [x] `uv run python -m contract_tests jwt` passes

## 3. Health and admin

- [x] `curl localhost:5001/healthcheck` returns exactly `{"status": "success"}`
- [x] `/healthcheck/details` returns 401 without a token
- [x] `/admin/` login works with your superuser
- [x] Admin lists open for borrowers, businesses, applications, loans, payments, forms
- [x] Change a configuration value (e.g. `pricing.fixed_fees_amount`): it is saved with an audit record and a new quote uses it. Change it back

## 4. Dashboard

In `umf-dashboard/development.env` set `GATSBY_APP_SERVER=http://localhost:5001/graphql` and `GATSBY_BASE_URL=http://localhost:5001`, then `yarn dev`. Note the old values so you can restore them.

### Login and access

- [x] Correct password logs in; wrong password shows an error
- [x] 5 wrong passwords block the account for 15 minutes, with attempts left shown; the next blocks are 1 hour, 5 hours, 30 days. An admin can remove a block (Django admin: Login blocks)
- [x] Change your password, log out, log in with the new one
- [x] The restricted user sees only their branch and cannot open or act on another branch's application
- [x] The restricted user has no disburse or role management actions

### Application queues

- [x] Prescreening, Resubmitted, Due diligence, Analyst review, Final review, Dismissed and Disburse each load
- [x] Paging and branch filter work; counts look right
- [x] Search by phone and by business name finds the application
- [x] Application detail shows borrower, business, photos, quote, comments, history and officer names

### Working an application

- [x] Add a comment, a contact attempt and a visit attempt
- [ ] Set category, branch and officer
- [ ] Edit borrower and business details; replace a photo
- [ ] Ask for a photo again: the application moves to Resubmitted and a push prints
- [ ] Change the quote: figures recalculate, borrower must accept again
- [ ] Move through the stages to final review; history records each move
- [ ] Decline an application, then reopen it

### Disbursement

- [ ] The dialog requests a code, and the code prints in the web terminal
- [ ] A wrong code and the old `6123` are refused
- [ ] The correct code disburses; a payout line prints; the loan appears with a schedule
- [ ] The same code cannot be used twice
- [ ] An application without accepted terms is refused
- [ ] An MTN number (`25677…`) is told to use Airtel
- [ ] Airtel wallet balance area does not break the page

### Portfolio, reports, settings

- [ ] Loan list loads; status, branch and weekly-arrears filters work
- [ ] Loan detail: balance, arrears, penalties and weekly schedule add up
- [ ] Add a manual payment: balance drops by that amount
- [ ] Waive a penalty: balance drops; you cannot waive more than was charged
- [ ] Weekly and monthly reports load; branch and officer filters work
- [ ] CSV export downloads and matches the screen
- [ ] Set a branch target and a portfolio
- [ ] Create and delete a user; create and delete a role
- [ ] A status change made elsewhere updates on screen without refresh (`/stream`)

## 5. Mobile app

In `umf_mobile/.env` set `API_BASE_URL=http://localhost:5001` (note the old value). On Android run `adb reverse tcp:5001 tcp:5001`. A phone connecting over Wi-Fi will be refused because local `ALLOWED_HOSTS` is localhost only.

### New borrower

- [ ] Request a code with a new Airtel number (`25670…`); it prints in the terminal; login works
- [ ] A wrong code is refused; 5 wrong codes lock the phone
- [ ] A 4th code request within 15 minutes is refused
- [ ] The application forms load and their validations work
- [ ] Photos upload and show again (files appear in `./uploads`)
- [ ] Submitting creates the application and shows a quote
- [ ] Quote figures are right: 10.5% interest and 6,000 fee at default settings
- [ ] Request a smaller amount works; a larger one than qualified is refused
- [ ] Accept terms; the status screen shows the right stage
- [ ] The application appears in the dashboard

### Existing borrower

- [ ] Log in as an imported borrower with an active loan (`2567000` + 5-digit id; pick one in admin)
- [ ] Loan balance and schedule match the dashboard
- [ ] Pay: a collection request prints and shows as pending
- [ ] Answer a resubmission request with a new photo
- [ ] A paid-up borrower is offered a new loan and can reduce the offer
- [ ] Closing and reopening the app keeps you logged in

## 6. Payments end to end

Make a payment in the app, note its transaction id in admin, then send the success callback (copy the body shape from `contract/callbacks.json`) to `/airtel_collect?token=local-uat-callback`.

- [ ] The loan balance drops by the amount
- [ ] Sending the same callback again does not credit twice
- [ ] A failed-payment callback leaves the balance unchanged and messages the borrower
- [ ] No token, or a wrong one, gets 401
- [ ] Paying the full balance closes the loan
- [ ] Overpaying carries the extra to the next loan once

## 7. Daily jobs

Run one at a time:

```bash
uv run python manage.py shell -c "from config.celery import app; app.loader.import_default_modules(); print(app.tasks['<task name>'].apply().get())"
```

Note counts before and after, then run it a second time.

- [ ] `loans.apply_late_payment_penalties`: only overdue loans; second run adds nothing
- [ ] Check one penalty by hand: 0.15% a day on the principal in arrears
- [ ] `users.reactivate_borrowers`: only borrowers past the cool-off
- [ ] `loans.transition_loan_statuses`: statuses make sense; second run moves nothing
- [ ] `loans.auto_decline_submitted_for_dismissal`: only applications older than 24 hours in that stage
- [ ] `payments.send_collection_alerts`: wording, amounts and help line are right; second run the same day sends nothing
- [ ] Expiry job shows as **disabled** in admin. Do not run it casually: it expires every open application older than 7 days
- [ ] Change a job's time in configuration, run `sync_schedules`, and the schedule updates

## 8. Security

`umf-backend/UAT_security_checks.md` has curl commands for these. Point them at `localhost:5001`.

- [ ] Staff queries without a token are refused
- [ ] A borrower token cannot read another borrower or business, or call staff operations
- [ ] Query depth over 15, or more than 10 root fields, is rejected
- [ ] `fileUploadUrl` refuses other file types and other people's phone numbers
- [ ] Upload path traversal (`/uploads/../…`) is refused
- [ ] With `config.settings.prod` and a required variable missing, the app refuses to start
- [ ] Introspection is off with prod settings (it is on locally, which is expected)

## 9. Cutover rehearsal (local)

- [ ] Re-run the import from section 1: it succeeds a second time
- [ ] Time it: **\_\_**
- [ ] Loans, payments and borrowers counts match the old database
- [ ] Five sampled loans show the same balance in old and new
- [ ] A token issued by Flask works on Django when both use the same `JWT_SECRET`

## Defect log

| #   | Section | What happened                                                          | Expected                      | Severity | Fixed in                 |
| --- | ------- | ---------------------------------------------------------------------- | ----------------------------- | -------- | ------------------------ |
| 1   | 0       | No CORS headers in Django                                              | Same allowed origins as Flask | Blocker  | Fixed 2026-12-01         |
| 2   | 3       | Configuration history showed no old value when a dated value was added | The value that applied before | Medium   | Fixed 2026-12-01, retest |

## Sign-off

- [ ] No open blocker or high defects
- [ ] Client env files restored to their old values

Result: pass / fail Signed: **\_\_** Date: **\_\_**

**Not covered locally:** real Airtel, SMS, push, email and S3; production data; deployment. These need staging.
