# Autonomous Decisions: For Your Review

You were away, so decisions that would normally need you were made by Claude and recorded here. Each entry says what was chosen, why, and how to reverse it. Nothing here is irreversible unless stated. Add a verdict in the last column when you review.

| # | Date | Phase | Decision | Why | How to reverse | Your verdict |
|---|---|---|---|---|---|---|
| A1 | 2026-11-21 | 0 | Python 3.13 and Django 5.2 LTS (not Django 6) managed by `uv` | Q8 open; 5.2 is the LTS and 3.13 matches the Flask venv | Change `pyproject.toml`, re-run `uv lock` | ☐ |
| A2 | 2026-11-21 | 0 | Repo created at `/Users/Gowa/Code/bored/umf/umf-backend-app` with its own `git init`, no remote, nothing committed or pushed | You named the repo (D19); pushing is an outward action I will not take unasked | Delete the directory | ☐ |
| A3 | 2026-11-21 | 0 | Flask-Admin routes are **not** recorded or ported. (Superseded by A8) | n/a | n/a | ☐ |
| A4 | 2026-11-21 | 0 | `/environment` and `/sentry-debug` are recorded in the contract as "do not port" | Security baseline says they are 404 in production | Add them back to the port list | ☐ |
| A5 | 2026-11-21 | 0 | Newly found route `/reports/export` (missed in the first inventory) is in scope for the reports phase | It exists in `app.py` | n/a | ☐ |
| A6 | 2026-11-21 | all | I do not commit, push, deploy, or write to production or AWS. AWS use is read-only. The local `umf` DB is only read; all writing tests use a copy | Outward actions and money data need your approval | n/a | ☐ |
| A7 | 2026-11-21 | all | When a business rule is unclear, I port the **current Flask behaviour** and put the question in `risks-and-open-questions.md` rather than guessing a new rule | D10; wrong money rules are costly | Edit the config default | ☐ |
| A8 | 2026-11-21 | 0 | **Your instruction:** `routes.json` removed; the admin is Django-driven (ModelAdmin generated from the models, not mirroring Flask-Admin views); Django best practices everywhere (settings split, apps under `apps/`, `AppConfig`, migrations, `ModelAdmin`, `TestCase`/pytest-django, no hand-rolled equivalents of what Django provides) | Direct instruction | n/a | ☐ |
| A9 | 2026-11-21 | 0 | **Finding, not a decision:** running the legacy jobs on the sanitized copy showed two are broken against the current schema: `collections_alert.py` queries `loans.loan_status` (the table is `loans.loan_statuss`), and `expire_loan_applications.py` inserts stage `expired`, which the DB check constraint `loan_application_stages_stage_check` forbids (no migration ever added it; local DB is at Alembic head `b3d5f7a9c1e2`). **Please check whether these two jobs actually work in production**: if they fail there, collection SMS reminders and application expiry have not been running | Observed in `contract/job_baselines.json` | n/a | ☐ |
| A10 | 2026-11-21 | 0 | For A9, the Celery ports are built to the **intended** behaviour (correct table name; expiry as specified), failing loudly per D13. The expiry stage needs a schema change (add `expired` to the check constraint), so it is queued for the Django-owned migrations (D17, Phase 4) and the task stays disabled by default in configuration until then | Faithful port is impossible when the legacy code cannot run | Enable the job config once the constraint exists | ☐ |
| A11 | 2026-11-21 | 0 | Sanitized copy `umf_contract` is built by `scripts/clone_db.sh` (target must end `_contract`/`_test`). It replaces phone, email, names, NIN, account numbers, FCM tokens, and sets all lender passwords to a known test password. Free-text fields (comments, business names, photo URLs) are **not** sanitized. I did not read personal values from the DB (an attempt to peek at sample values was blocked and I did not retry) | Contract tests need real-shaped data without real identities | Re-run the script with extra SQL | ☐ |
| A12 | 2026-11-21 | 0 | Installed Redis with Homebrew (`brew install redis`) and started `redis-server` on 6379 | Flask and the new app both need Redis (OTP limits, cache, Celery broker); none was installed | `brew uninstall redis` | ☐ |
| A13 | 2026-11-21 | 0 | **Finding (please verify on staging):** legacy `src/auth/throttle.py` calls `cache.add(key, 0)` then Redis `INCR`. With Flask-Caching 2.3.1 and `RedisCache` (the production setting) the counter is stored pickled, so `INCR` raises "value is not an integer" and **`/login` returns 500** (same code path for OTP and rate limits). Tests use `SimpleCache`, so they miss it. Not fixed in Flask (D1). The Django app implements throttling with native Redis `INCR`/`EXPIRE`. My contract runner patches it only in its own wrapper | Reproduced with Redis 8.10 locally | Apply the same patch to Flask if prod is affected | ☐ |
| A14 | 2026-11-21 | 1 | Django apps follow the DB schemas (`users`, `loans`, `payments`, `businesses`, `forms`, `mobile_app`), not the finer domain split in `target-architecture.md` | Models are unmanaged and each table lives in exactly one schema; one app per schema keeps models and admin obvious | Move models between apps (no DB effect) | ☐ |
| A15 | 2026-11-21 | 1 | Tests that need existing tables use `umf_contract`; a guard refuses to run tests against `umf` | Real-shaped data must not be modified by tests | n/a | ☐ |
| A16 | 2026-11-21 | 1 | `USE_TZ = False`: the Django app uses naive UTC datetimes | Existing columns are `timestamp without time zone` holding UTC and Flask returns naive values; aware datetimes would change API output | Turn on `USE_TZ` and convert columns later | ☐ |
| A17 | 2026-11-21 | 1 | Generated Django admin for legacy tables is **view-only** by default. Edits arrive per model in later phases, through services | Free-form edits of unmanaged money/identity tables bypass business rules; Flask-Admin allowed them, so this is stricter on purpose | Remove the overrides in `LegacyModelAdmin` | ☐ |
| A18 | 2026-11-21 | 1 | Configuration seed values (interest 0.105, fixed fees 6000, minimum 100000) are applied by migration `configurations/0002` so every environment, including local, gets them | They are UMF's production values | Edit or delete the rows in the admin | ☐ |
| A19 | 2026-11-21 | 1 | Test database = clone of `umf_template_test`, itself a sanitized dump of `umf_contract`, made by `scripts/clone_db.sh` | Django's runner needs a template nothing else is connected to | n/a | ☐ |
| A20 | 2026-11-21 | 1 | Ran `manage.py migrate` against the real local `umf` database. It only created the `django` schema (18 tables: auth, admin, sessions, celery beat, configurations) and seeded 3 config rows; a before/after catalog checksum of all existing schemas is identical. Created a local-only admin user `admin` / `local-admin-pass` | "Make local work" (D15) | `DROP SCHEMA django CASCADE` | ☐ |
| A21 | 2026-11-21 | 2a | Legacy `ErrorMessage.raise_error(message)` overwrote the shared error's own message, so after one call every later raise of that error showed the stale text. The Django port keeps the codes and messages but does not mutate shared state | Latent Flask bug; output for the first raise is identical | Restore the mutation | ☐ |
| A22 | 2026-11-21 | 2a | Phase 2 split into slices 2a to 2g, each planned, built, tested, and UAT'd | The schema has 54 mutations and 43 queries | n/a | ☐ |
| A23 | 2026-11-21 | 2a | Legacy `verifyBorrowerToken` refresh issues the new token without the `phone_number` claim, so the refreshed token cannot authenticate any later request. The port keeps the claim | Latent Flask bug; unrefreshed responses are identical | Drop the claim to match | ☐ |
| A24 | 2026-11-21 | 2a | The order of `permissions` lists is unspecified in Flask (database heap order; a few rows were physically rewritten so order differs from id order). Django returns them ordered by `role_permissions.id`; contract tests compare `permissions` as unordered (with duplicates kept) | Order carries no meaning for clients (they test membership) | Order by `ctid` to mimic heap order (fragile) | ☐ |

## A25. Authentication uses Django's auth framework, not hand-rolled decorators (changed after review)

Review feedback: the first cut copied Flask's decorators. Now `apps/api/authentication.py` has a Django authentication
backend (`JWTBackend`), a permission backend (`LenderPermissionBackend`), and `request.user` / `user.has_perm("view_lenders")`
in resolvers (`login_required`, `permission_required`). **DRF token auth was not used:** DRF `TokenAuthentication` issues
opaque, non-expiring DB keys with no claims, which would log out every dashboard and mobile session at cut-over and
doesn't match the 8 h / 720 h lifetimes; DRF isn't in the stack (GraphQL). The token stays a JWT (PyJWT) purely for
cut-over compatibility (D8). Once both clients are re-pointed and tokens can be re-issued, moving to `simplejwt` or
sessions is possible. Open question for you: do you want a hard cut-over where everyone logs in again? If yes, the
JWT compatibility code can be dropped.

## A26. Contract differences that came with the new models (D21/D22)

All reversible in the GraphQL layer; none touches data. Please review.

| Difference | Why |
|---|---|
| `RoleObject.createdAtUtc` is always `null` | Roles are Django groups, which have no creation time. The field stays in the schema. |
| Unset text columns are `""` in the database, GraphQL returns `null` for `LenderObject.branch` | Django convention (no NULL on text). The golden comparison treats `""` and `null` as equal. |
| `permissions` lists each permission once (Flask repeated it per role); `roles` is ordered by id | De-duplicated by Django's group permissions. Compared as sets. |
| A valid token whose owner no longer exists, or a deactivated lender, gets `Permission denied. User not found` (was `E1002` for some operations) | One guard for all operations. |
| Staff-only operations refuse borrowers (`Permission denied. Staff only`) and client-only operations refuse staff (`Clients only`) | New, from D22. Flask would have let any valid token through to the resolver. |
| New passwords are PBKDF2; imported Flask-Bcrypt hashes (`bcrypt$…`) still verify and upgrade on next login | Django default; both hashers are enabled. |
| 5 `business_transactions` rows with no business were not imported | Orphans in the old data (reported by the import). |
| Several photo/channel/status columns widened from the old varchar limits | The old data had values over the limits Django would have set. |

## A27. Forms: permissions tightened (confirmed by you), and two Flask bugs not copied

- **Confirmed by you:** only staff may change forms. `createForm` needs `create_form`; `updateForm`, `createFormField`,
  `updateFormField`, `createFormFieldValidation` and `deleteForm` need `modify_forms`. Flask let `deleteForm` run with no
  sign-in at all and the others with any token (even a borrower's). **Before cutover:** check which production roles hold
  `modify_forms` and `create_form`, and grant them to whoever edits forms in the dashboard today; those users get
  "Permission denied" otherwise.
- `formFieldValidations(formFieldId)` returned *forms* in Flask (it queried the wrong table). Now it returns that field's validations, as its type says.
- `createFormFieldValidation` with a custom `validation` crashed in Flask (it passed `errorMessage` to a model without that column). Now `message` is used, falling back to `errorMessage`.
- `createForm` resolves `nextFormTitleKey` to `nextFormId` when that form exists (Flask left `nextFormId` empty), and creating a form whose `titleKey` exists updates it (Flask's upsert behaviour).
- Forms of the same `formIndex` come back ordered by id (Flask: arbitrary).

## A28. Borrowers, businesses, photos, devices, push tokens (slice 2c): what changed from Flask

| Flask behaviour | New behaviour | Why |
|---|---|---|
| Reading a borrower's or business's `photos` **created empty photo rows** for every missing type | Missing types are returned as unsaved placeholders (`id: null`, status `UNKNOWN`, no urls); a read never writes | A GraphQL query must not change data. Check the dashboard does not rely on an id for a never-uploaded photo type |
| `fcmToken` always returned `null` (its resolver was misnamed and never ran) | Returns the signed-in borrower's registered push token, or `null` | The query's evident purpose. Check the mobile app does not depend on always getting `null` |
| `deviceInfo(deviceId)` failed with a decoding error for plain ids | Returns the caller's devices, optionally one device | Bug fix (the golden recording of the error is kept as history) |
| Re-sending sign-up appended another next-of-kin and photo row each time (about 2 per borrower in the data) | One next-of-kin per relationship, one photo per url; repeats update | Idempotent sign-up |
| `createBorrower`/`createBusiness` accepted any token | Still any valid token (the account does not exist yet at sign-up), but the phone in the request must equal the token's | E2002 as before |
| Staff could call borrower-only operations and vice versa | Client operations (`currentBorrower`, `currentUserBusiness`, `updateBusiness`, `createDeviceInfo`, `updateFcmToken`) refuse staff; staff operations refuse clients | D22 |
| `borrower(id)`/`business(id)` allowed the owner or any lender | Same (owner or any staff) | unchanged |
| Missing business for `currentUserBusiness` printed a Python builtin in the message | "E1001 ... Business not found" | bug |
| A mobile money number made the phone "verified" | Same | unchanged |
| Photos/enums stored as display text | Same data; enums are Django `TextChoices` (stored value = old text, GraphQL name = old enum name) | one definition drives model, admin, GraphQL |
| `reactivate_borrowers` job (raw SQL) | `users.reactivate_borrowers` Celery task over the ORM, cool-off days from configuration, 22:05 UTC, idempotent | same effect; on the baseline data it changes nothing, as before |
| `sendFcmMessage` sent through Firebase | Goes through the notification backend: prints to the terminal locally; the live Firebase backend is still to build | D20 |

Also: a borrower has exactly one business and one push token (database-level `OneToOne`; the old data already obeyed this).

## A29. Loan applications and quotes (slice 2d)

**Data-integrity finding (fixed, please read).** The golden comparison of the borrower's quote showed every imported
timestamp 3 hours early. Cause: the new columns are timezone-aware (Django's default), the old ones were naive UTC, and the
import ran in the server's own time zone (Africa/Kampala). The import now sets `TIME_ZONE 'UTC'` and fails the whole
import if any loan quote, loan or borrower time differs from the old data. **Any database imported before this fix is
wrong** (my local `umf_app` and the test template were rebuilt). The Phase "rebuild" UAT claimed row counts and money totals
matched, which was true, but it did not check times; that gap is now closed in the import itself.

**Officers and stage history (the side-agent note, checked).** On the sanitized copy: the old officer rule (staff on the
first row of a stage) and the new `LoanOfficer` table agree for all 17,265 application-stage pairs; every row left out of
the history is a never-started "note" row, and every application that has one for `declined` also has a real declined row;
the 156 left-out `final_review` rows are officer assignments for a stage never entered. Applications with no open stage
(28) take the last stage they finished, or `incomplete` if none. The same checks now run inside the import and roll it back
on any difference. Still to do before cutover: compare officer names for a sample of real applications in both dashboards.

| Decision | Detail |
|---|---|
| Pricing is configuration | `apps/loans/pricing.py` reads interest, fees, minimum, maximum, term, quote age and growth from the configurations app (seeded production values: interest 10.5%, fixed fee 6,000, minimum 100,000). Hand-calculated test cases pass |
| Due dates skip the holidays in the `public_holidays` table | Flask compared a timestamp with midnight, so its holiday list never matched; only weekends were skipped |
| Staff actions on an application are branch-scoped | Flask scoped only the stage change and reads; comments, contact and visit attempts, category, officer, resubmission and quote changes now check the branch too |
| `loanApplications` pages in the database; a page may hold at most 1,000 rows | Flask loaded without limit (over 60 s on the heavy queries). If a client asks for more than 1,000 in one page it will be refused |
| `currentStage` on an application returns the current stage | In Flask it always returned `null` (a comparison bug) |
| Reading no longer repairs data | Flask reactivated an application on read when a loan was active with an inactive application; the application is shown as it is |
| Expiry job exists and is **off** | The old job never succeeded (it inserted a stage the database forbade). Turning it on expires every open application older than 7 days at once; review `expirable_applications()` first |
| Auto-decline hours are configuration (24) | `jobs.auto_decline.hours` |
| `Loan.interest` stays the interest *rate* (0.10) | As in the old data; the quote's `interestAmount` is the amount |
| Deferred to slice 2e | `reduceLoanQuote`, `reborrowerQuote` (need the loan balance), the `loan` fields, `loanOfficers` (reports) |

## A30. Loans, penalties and status jobs (slice 2e)

- **Penalty rate is exact (0.15%), not the old float.** 81 of 255 sanitized loans are 100 lower than the old job's figure; see `phase-2e-uat.md` C. Needs your confirmation.
- **The old penalty rule is ported with its early-payment flaw fixed (A31).** The rule from the approved quotation is still Phase 5. `penalty.base = total_principal` selects it; any other value refuses to run.
- **A loan's status is a stored column kept current by the daily job and by payments; reading never writes.** Flask recomputed it (and wrote) on every read. A loan whose state changes between two daily runs shows the earlier status until the next run, as the old stored status did.
- **`most_recent_paid_up_loan`** is the newest loan whose payments add up to at least its amount, as before. `mostRecentPaidUpLoan` is hidden while a loan is running.
- **Repeat borrowers:** a new application no longer copies the old application's creation date (the old code did, which would have made the expiry job treat it as old).
- **Weekly-arrears filter** checks only loans that are `current` and pages the rest in SQL.
- **`PaymentStatusesType`:** providers also store their own message text in the status column; only values the contract lists are returned as a status, others come back `null` (Flask would have errored on them).
- **Page limit** (A29) also applies to `loans`.
- Moved to 2g: portfolio, branch targets and public holidays (they belong to the reports domain).

## A31. Penalty job: early payments reduce the amount penalised (you asked for this to be fixed)

The old job ignored payments made on or before the due date, so a part-paid loan was penalised on its whole principal.
`LegacyPenaltyRule` now subtracts every payment made up to the due date before the daily penalty starts, and later payments
from the day they are made. Effects on the sanitized copy: 36 of 255 loans lower, 1,183,600 in total; with the exact rate
(A30) 91 loans differ from the old job, 12,177,627.50 against 13,367,527.50 in total. Still open from the penalty documents
(P2): payments are all treated as reducing principal, with no interest-first order; that needs UMF's answer for the new rule.
**Before cutover:** run both rules on the real data and tell UMF the real number of loans and amount changed.

## A32. Payments, callbacks, disbursement and alerts (slice 2f)

- **Disbursement needs a real one-time code (security fix).** Flask compared the code with the constant `"6123"`; the real check was commented out. Now the code must be the one sent to the lender's phone (the same OTP service as lender login, 6 digits, 3 sends per window, 5 wrong tries lock). Every rule is checked first so a refusal does not burn the code. The dashboard must request the code with `requestLenderOtp` first.
- **Order of checks changed**: the old code checked the limit using the quote before checking that a quote exists (it crashed without one); now no quote gives E2005.
- **Payout outside a transaction.** The provider call is made after the loan and stage are saved and before the outcome is recorded, never inside one database transaction, so a rollback cannot hide a payment that was made.
- **Callbacks fail loudly.** A processing error returns 500 so the provider retries; the crediting is idempotent (`LoanPayment.collection` is unique). Malformed bodies return 400. The old code swallowed every error and always answered 200.
- **Disbursement audit** is a `BorrowerAlert` (message type `disbursement`); the old code stored it as a fake `BorrowerOtp` row.
- **MTN**: token cached with expiry (the old code kept one forever); credentials are explicit settings; payouts stay off; callbacks are still only acknowledged.
- **Money never moves locally**: `PAYMENTS_BACKEND=console` prints and accepts; production defaults to `live`.
- **Collection alert job** uses the loan's own schedule (no second copy of the arithmetic), dedupes within a day, and records each message. The old job's SQL referenced `loans.loan_status`, which does not exist.
- A new application's `LoanPayment.payment_type` gains `overpayment_credit`.

## A33. Reports, staff management, streams, uploads (slice 2g)

- **MTN is switched off** (`MTN_ENABLED=false`): not set up in production. A borrower with an MTN number gets "MTN payments are not available yet, please use an Airtel number". The MTN provider code stays, tested against a fake session.
- Portfolio, delete-lender, node and collection-target fixes: see `phase-2g-uat.md` section C.
- **Reports use stored data only:** the outstanding portfolio is today's active loans, as in Flask (no history is kept); PAR is rebuilt as of the end of the period from each loan's schedule and payments made by then.
- **`/stream` events travel over Redis** so every web process sees every event (Flask used an in-process queue, so a second worker would have missed them).
- **Uploads** go to S3 with a signed URL in production (`UPLOADS_BACKEND=s3`) and to `./uploads` locally; the file server route exists only for local development.
- Staff and role management completes the contract: `createLender`, `deleteLender`, `createRole`, `deleteRole`.

## D24. Cutover is a freeze, a purge and a re-import (you chose this)

No continuous sync. While the new app is being tested the old system keeps running and the new database is thrown away and rebuilt
from a fresh copy as often as needed (`scripts/reset_and_import.sh`). At cutover: stop writes to Flask, back up, purge and re-import,
verify, switch. A parallel run before that is read-only comparison, never two live systems. See [cutover-plan.md](cutover-plan.md).
