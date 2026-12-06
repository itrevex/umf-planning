# Decisions Log

Each entry records what was decided, why, and its status. Add new entries at the bottom; don't rewrite old ones. To change a decision, add a new entry that supersedes it.

Status values: **Agreed**, **Proposed** (recommended, not yet confirmed), **Superseded**.

---

### D1: Build a new Django app; do not modify `umf-backend`
- **Date:** 2026-11-14
- **Status:** Agreed
- **Decision:** Create a separate Django project alongside `umf-backend`. Leave the Flask code untouched.
- **Why:** No risk to production during the rebuild, and a clean slate allows better structure. The Flask app remains the reference implementation.

### D2: Same external contract ("same output")
- **Date:** 2026-11-14
- **Status:** Agreed, amended by D14 (baseline is hardened `master`) and D16 (penalty rule is a deliberate change)
- **Decision:** The Django app must expose the same GraphQL schema at `/graphql` with identical responses, the same REST, callback, and health endpoints, and accept the same JWTs.
- **Why:** `umf-dashboard`, `umf_mobile`, and payment providers (MTN, Airtel, Africa's Talking) must not need changes.

### D3: Same database schema; Django does not own it (initially)
- **Date:** 2026-11-14
- **Status:** Agreed, amended by D15 (DB connection) and D17 (schema ownership moves to Django at cutover)
- **Decision:** All Django models for existing tables are `managed = False`. Alembic, in `umf-backend`, stays the single owner of schema changes until the Flask app is retired. Django-internal tables (auth, admin, sessions, contenttypes) go into a **separate Postgres schema** so existing schemas stay untouched.
- **Why:** The Flask app, `umf-backend-jobs`, and the Django app will all read and write the same DB during the transition. Only one tool may migrate it.

### D4: Goals of the rebuild: efficiency, DRY, separation of concerns, better admin
- **Date:** 2026-11-14
- **Status:** Agreed
- **Decision:** These are explicit success criteria, beyond parity.
- Efficiency: `select_related`, `prefetch_related`, and dataloaders, with no N+1 queries.
- DRY: shared base mutations, permissions, and pagination.
- Separation of concerns: models, selectors, services, and thin API and admin layers.
- Better admin: Django admin replaces Flask-Admin.

### D5: Contract-first, with golden tests before any porting
- **Date:** 2026-11-14
- **Status:** Proposed
- **Decision:** Before writing Django code, snapshot the current GraphQL SDL. Record golden request and response pairs, sample JWTs, and callback payloads from the Flask app. A contract test suite runs against **both** apps and diffs the results.
- **Why:** Only 3 of the 55 test files in `umf-backend` exercise `/graphql` end to end. Without a contract suite, "same output" can't be verified.

### D6: Layered app structure (models / selectors / services / API)
- **Date:** 2026-11-14
- **Status:** Proposed
- **Decision:** Each Django app contains `models.py` (data only), `selectors.py` (reads), `services.py` (business logic and writes, with transaction boundaries), `graphql/` (thin), `admin.py`, and `tests/`. GraphQL, admin, and views call services and selectors only. They never touch the ORM directly. See target-architecture.md.

### D7: GraphQL library: graphene-django 3
- **Date:** 2026-11-14
- **Status:** Agreed (D19)
- **Decision:** Use graphene-django 3, not Strawberry.
- **Why:** It is closer to the current graphene 2 schema, which makes exact parity easier. The graphene 2 → 3 differences (enum serialization, type and connection naming) must be handled explicitly and caught by the SDL diff.

### D8: JWT compatibility via custom middleware (not Django auth users)
- **Date:** 2026-11-14
- **Status:** Proposed
- **Decision:** Implement PyJWT-based auth that issues and accepts tokens identical to Flask-JWT-Extended's: same secret, same claims, headers plus the `access_token_cookie` cookie. Do not migrate to Django's `User` model for API users.
- **Why:** Existing sessions and tokens must keep working through cutover.
- **Update (2026-12-01):** For staff this is replaced by D22: they **are** Django users (`users.Lender` is `AUTH_USER_MODEL`, with groups and permissions). Borrowers stay outside Django's user model (your choice). Only the token format part still stands.

### D9: Port by domain, cut over incrementally
- **Date:** 2026-11-14
- **Status:** Proposed (order extended by D13: Celery tasks are ported with their domain)
- **Decision:** Port one domain at a time, in this order: users/auth → forms → businesses → loan applications → loans → payments → reports. Each domain is done when its contract tests pass. Cut over route by route behind a proxy, callbacks first, then `/graphql`.
- **Why:** Keeps the period of maintaining two codebases short, and limits blast radius.

### D10: Port business logic faithfully; don't reimagine it
- **Date:** 2026-11-14
- **Status:** Agreed, amended by D16 (penalty and weekly cadence are new behaviour, not ported)
- **Decision:** The domain rules (loan quotes, disbursements, collections, stage transitions, reports) are ported as-is in behaviour. Code structure can change, but outputs cannot.
- **Why:** These rules encode accumulated bug fixes, for example "loan mismatch bug" and "allow reducing repeat client loan".

### D11: Secrets and config from environment only
- **Date:** 2026-11-14
- **Status:** Agreed
- **Decision:** No hardcoded secrets in the new app. The Flask app currently hardcodes `SECRET_KEY` and the Sentry DSN in `app.py`. Settings are split into base, local, and prod.

---

### D12: The Django app replaces both `umf-backend` and `umf-backend-jobs`
- **Date:** 2026-11-21
- **Status:** Agreed
- **Decision:** The new app is the single backend. `umf-dashboard` and `umf_mobile` are repointed at it. `umf-backend` (Flask) and `umf-backend-jobs` are retired once cut over; D1 still holds (Flask is not modified meanwhile). The rebuild may improve efficiency, structure, and readability wherever the external output does not change. Code must be DRY and easy to read: small functions, one place per business rule, and no clever abstractions that make the code harder to follow.
- **Why:** Two backends plus a jobs repo means business rules exist in several places. The goal is one codebase.
- **Consequence:** The clients only need a base-URL change, which is exactly why the contract (D2, D5) must hold.

### D13: Scheduled jobs become Celery tasks in the Django app
- **Date:** 2026-11-21
- **Status:** Agreed
- **Amended by D25:** the broker is Amazon SQS, not Redis.
- **Decision:** Replace the six scripts in `umf-backend-jobs` with Celery tasks (Redis broker, Celery beat for schedules, schedules in code, UTC). Tasks are thin wrappers over services, idempotent, non-overlapping, and fail loudly. One writer per job during cutover (never old cron and Celery together). Supersedes roadmap Phase 4 item and open question Q7. Details in [celery-jobs.md](celery-jobs.md).
- **Why:** Removes duplicated rules and raw SQL, shares config, SMS, and logging with the API, and removes a repo and its separate deployment.

### D14: The contract baseline is hardened `master`, including the security work
- **Date:** 2026-11-21
- **Status:** Agreed
- **Decision:** "Same output" (D2) is measured against `umf-backend` `master` at `3e3cc87`, which already contains the `security-hardening` branch. All security behaviours are requirements, listed in [security-baseline.md](security-baseline.md). The existing UAT checklist (`UAT_security_checks.md`) becomes part of the contract tests. The snapshot commit `2bde321` named in older docs does not exist in the repo and is replaced by `3e3cc87`.
- **Why:** The Django app must not ship less secure than what it replaces.

### D15: Same database, same connection settings, local and prod
- **Date:** 2026-11-21
- **Status:** Agreed
- **Decision:** The Django app connects to Postgres through the same `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` variables the Flask app uses. Locally this is the existing `umf` database on `localhost:5432` (schemas `app`, `businesses`, `dbt`, `forms`, `loans`, `payments`, `public`, `users`; Alembic revision `b3d5f7a9c1e2`; it holds real data, e.g. 834 loans). In production the same settings point at the production database. No code path differs between environments, only env values. Django-internal tables (auth, admin, sessions, contenttypes, and any Celery tables) live in a separate `django` schema.
- **Why:** Local results are then meaningful for prod, and the contract and reconciliation tests run against real-shaped data.
- **Local first (2026-11-21):** the immediate goal is a working local app against the local `umf` DB. Production connection is deferred ("cross that bridge when we reach it"). **Fallback** if connecting directly to `umf` is not workable (for example the Django models cannot be unmanaged against it, or we want Django to own the schema early): export the data from `umf` (`pg_dump --data-only`, schema by schema) and import it into a new database that Django creates and owns. This is also the route to a clean throwaway DB for tests. The same export/import must be proven against the schema, because it is what we would repeat for any environment move.
- **Safety:** Because local data is real-shaped, treat the local `umf` DB as sensitive. Contract and penalty reconciliation tests run against a copy (`umf_django_test` or similar), never by writing to `umf` in tests. Confirm the prod DB user can `CREATE SCHEMA django` (open question Q9).

### D16: Penalty rule and weekly cadence are a deliberate change, delivered after parity
- **Date:** 2026-11-21
- **Status:** Agreed in principle (quotation approved 2026-11-21; values configurable per D18). Rule details P2 to P9 still to be confirmed by UMF finance.
- **Decision:** First port the **current** penalty behaviour faithfully (`LegacyPenaltyRule`, including the 90-day cap and round-up-to-100). Then add `PrincipalArrearsRule` (0.15% per day on principal in arrears only) and weekly cadence (monthly = 4 weeks) behind configuration (D18: rate, base, cap, rounding, grace, effective date are all configurable values, not constants), with historical loans untouched and no retroactive posting unless UMF approves a reconciliation rule. Run both rules on local data and diff before switching.
- **Why:** Mixing a rule change into the port makes contract diffs unexplainable. Doing it after parity keeps the port verifiable and the change reviewable.

### D17: Django owns the schema from cutover
- **Date:** 2026-11-21
- **Status:** Proposed
- **Decision:** Until cutover, no schema changes (Alembic in `umf-backend` stays the only owner, D3). At cutover, baseline Django migrations with fake-initial from Alembic head, and freeze Alembic. All later changes, including any additive columns for the penalty and cadence work (D16), are Django migrations.
- **Why:** Needed so D16 can add columns without three tools migrating one database. Replaces the earlier "Phase 4" timing; the roadmap is reordered accordingly.

### D18: A configurations app holds UMF business values in the database, with code defaults
- **Date:** 2026-11-21
- **Status:** Agreed
- **Decision:** Pricing, sizing, penalty values, collection alert days and schedules, job run times, and similar UMF-decided values live in a `configurations` app: a registry in code (type, default, validation), overrides in the DB, an audit trail, and admin editing. They are **not** environment variables. Env keeps secrets, infrastructure, and security switches. Beat schedules become editable through `django-celery-beat`. Details and the inventory are in [configurations-app.md](configurations-app.md). This amends D11 (env-only config) and D13 (schedule in code).
- **Why:** UMF changes these values; they should not need a developer or a deploy, and they need an audit trail because they drive money.

### D19: Repo name and GraphQL library
- **Date:** 2026-11-21
- **Status:** Agreed
- **Decision:** The new repo is named `umf-backend-app`, a sibling of `umf-backend`. Use graphene-django 3 (confirms D7).
- **Why:** User choice. Supersedes the `umf-django` placeholder used in earlier docs.

### D20: Local environment sends SMS, push notifications, and email to the terminal
- **Date:** 2026-11-21
- **Status:** Agreed (your instruction)
- **Decision:** In the `local` settings every outbound channel (Africa's Talking and Twilio SMS, Firebase push, email, and later any provider call that has side effects outside our system) uses a **console backend** that prints the message to the terminal and sends nothing. Real providers are used only when the environment variable `NOTIFICATIONS_BACKEND=live` is set **and** the settings are not `local`. Payment provider calls (MTN, Airtel) follow the same rule: console/dry-run locally. Backends are selected by one setting per channel in `apps/notifications` so nothing else in the code knows which is active. Celery tasks that send alerts therefore print locally too.
- **Why:** The local DB holds real-shaped data including real phone numbers; a local run must never message a real borrower or move money.


### D21: New Django-owned models; legacy data is imported once (supersedes D3, D17, A14, A17)
- **Status:** Directed by the user.
- **Decision:** No unmanaged models over the Flask schema. The app has its own, cleanly designed, migrated models in one new database (`public` schema, no per-domain Postgres schemas). Existing data comes over once **inside PostgreSQL, not through the ORM**: `scripts/import_legacy.sh <old_db> <new_db>` loads the old schemas next to the migrated tables, runs `db/import_legacy.sql` (one transaction of `INSERT … SELECT`, keeping primary keys so Relay global ids stay valid, printing a per-table report, failing if loan, payment or collection totals differ), then drops the old schemas. The GraphQL contract is unchanged; the models are free to differ from the old tables.
- **Consequences:** `LegacyModel`, `UtcNow`, `generate_models.py`, the `django` schema trick, the `migrate` override, `register_legacy_models` and the Python importer went. The admin is a normal Django admin and can be editable where it makes sense.

### D22: Staff and clients are different kinds of user
- **Decision:** `users.Lender` becomes the `AUTH_USER_MODEL` (phone-number username, `is_staff`, `is_active`). Legacy roles become Django `Group`s and legacy permissions become Django `Permission`s, so `user.has_perm()` and the admin use the same rules. `Borrower` is a client: a plain model that is authenticated by token but never staff. Resolvers are guarded `staff_required` (staff, optionally with a permission) or `client_required`, and `request.user` is a `Lender` or a `Borrower`. `/graphql` stays one URL for compatibility.

### D23: Tests live with their app
- **Decision:** `apps/<app>/tests/` (Django convention), `config/tests/` for settings and wiring, `contract_tests/tests/` for the harness. The top-level `tests/` tree is removed. Shared fixtures in `apps/core/testing.py` and a root `conftest.py`.

### D24: Cutover is a freeze, a purge and a re-import
- **Status:** Agreed (your choice). Recorded in full in [autonomous-decisions.md](autonomous-decisions.md); steps in [cutover-plan.md](cutover-plan.md).

### D25: No Redis; Postgres for shared state, Amazon SQS as the Celery broker (supersedes the Redis broker in D13)
- **Date:** 2026-12-01
- **Status:** Agreed (your instruction). Built and tested locally; not yet run against a real SQS queue.
- **Decision:** Rate limits, one-time codes (hashed), revoked tokens and `/stream` events are Postgres tables. Configuration overrides and the wallet balance are cached per process. Celery uses one SQS queue; each job takes a Postgres advisory lock. Tests need Postgres only.
- **Why:** Cost: no cache server to pay for, and the infrastructure is being redesigned.
- **Consequences:** Two more queries per GraphQL request. A configuration change reaches other processes within 60 s, a forgotten wallet balance within 300 s. `MAX_STREAMS` is a limit per process. Codes and logouts held in Redis are not carried over.

### D26: Standardise on the conventions of the `centenary` project; the infrastructure will be redesigned
- **Date:** 2026-12-01
- **Status:** Direction agreed (your instruction). The order and extent of the work are proposed, see [standards-alignment.md](standards-alignment.md).
- **Decision:** `../../centenary` (backend `cente-leads-backend`, infrastructure `cente-leads-iac`) is the reference for how this code is written and run. UMF moves toward it. The external contract does not change (D2), so GraphQL stays.
- **Why:** One standard across the projects you write.
- **Consequences:** Hosting (Q6) is decided as part of the redesign, not by extending the current `umf-iac`.

### D27: Password login blocks grow with repeat offences; an admin can remove them
- **Date:** 2026-12-01
- **Status:** Agreed (your instruction)
- **Decision:** Five wrong passwords block the account name for 15 minutes, then 1 hour, 5 hours and 30 days ("1 month") on each further set of five. A successful login starts again. An admin removes a block in Django admin (Login blocks, or the "Remove login block" action on a staff member).
- **Consequences:** Anyone who knows a staff phone number or email can get it blocked for 30 days with 20 wrong guesses spread over about 6 hours, until an admin removes it. Email and phone are counted separately. The Django admin login itself is not covered. Differs from Flask (15 minutes only).

## D28. Where the new infrastructure lives (2026-12-01)

- **Decision:** London (`eu-west-2`), the existing AWS account, a new Terraform repository `umf-app-iac`. dbt is not used and is not carried over. Plans: [infra/](infra/README.md).
- **Why:** the production data and API are already in London; the user's requirement is that data is in Europe.
- **Note:** London is not in the EU. A requirement that says "EU" would mean Frankfurt.

## D29. Secrets come from AWS Secrets Manager at runtime; no `.env` files (2026-12-01)

- **Status:** Agreed (your instruction)
- **Decision:** As `centenary`: one runtime secret per environment, passed to the container as `RUNTIME_CONFIG` at the version labelled `LIVE`; database credentials in their own secrets. See [infra/target.md](infra/target.md#secrets).
- **Consequences:** The app reads the task environment, then the runtime secret, then a default. Locally no secrets are needed.

## D30. Photos are private (2026-12-01)

- **Status:** Agreed
- **Decision:** The photo bucket is private. The database keeps plain addresses; the API returns signed ones that expire (1 hour by default). The mobile app and dashboard need no change.
- **Consequences:** A copied link stops working. A viewed photo gets a new address on each request, so apps download it again. The Django admin shows the plain address, which will not open.

## D31. People sign in through IAM Identity Center (2026-12-01)

- **Status:** Agreed (your instruction). Not yet done.
- **Decision:** IAM users are removed in favour of IAM Identity Center, in the order in [infra/access.md](infra/access.md).

## D32. Staging is ephemeral (2026-12-01)

- **Status:** Agreed (your instruction)
- **Decision:** Staging is created when needed, such as while testing this migration, and destroyed afterwards. Registry, secrets, certificate and buckets stay in a small `foundation` stack. Production is always on.
- **Why:** Cost: about 95 a month if left on, a few dollars a month when down (estimates).
- **Consequences:** Bringing it up must be one command and loads a masked database each time. A deploy never creates it. Staging builds of the apps do not work while it is down.

## D33. All infrastructure is managed by Terraform in `umf-app-iac` (2026-12-01)

- **Status:** Agreed (your instruction)
- **Decision:** A new VPC and a secure rebuild. Everything that stays is in `umf-app-iac`; roles and resources that do not serve the app are deleted. What will be deleted is not imported first (see [infra/inventory.md](infra/inventory.md)).
- **Consequences:** No changes by hand once Terraform manages a resource. IAM Identity Center stays in the management account.

## D34. The `/stream` live feed is removed (2026-12-01)

- **Status:** Agreed (your choice)
- **Decision:** The new backend has no `/stream`; the dashboard and mobile code for it is deleted. This is a deliberate exception to D2 (unchanged contract).
- **Why:** It needed no sign-in, and nothing used what it sent: the dashboard ignored the messages and the mobile app never opened it. Borrowers learn of payment results by push notification.
- **Consequences:** No long-lived connections to run behind the load balancer. If live updates are wanted later, build them with sign-in and per-user filtering.

## D35. Repayment cadence and penalty rule are set per loan (2026-12-02)

UMF's rule (`umf-backend/penalty calculations.pdf`): 0.15% a day on the **principal balance in arrears**, posted every day
while principal is in arrears; interest is never part of the base. Built as `PrincipalInArrearsRule` beside the old
`LegacyPenaltyRule`; supersedes the "arrives in Phase 5" note in D16.

- Each loan stores `cadence` (`weekly` default, or `monthly`), `instalment_count` and `penalty_rule`, copied from
  configuration when the loan is made. Loans that already exist keep weekly, their derived count and the old rule, so
  nothing running is recalculated differently. Changing a setting only affects loans made afterwards.
- Monthly means one instalment per calendar month (same day, last day of a short month); the final due date is the loan's
  end date, moved to a working day. Weekly is unchanged: seven-day periods.
- A missed instalment of either cadence charges the rate on its unpaid principal from the day after it fell due (plus
  `penalty.grace_days`), up to `penalty.arrears_max_days` (0 = no cap), rounded up to `penalty.arrears_rounding_step`
  (1: whole shillings, so UMF's example stays 12).
- Payments clear interest first, then principal, oldest instalment first, then penalties. Computed from the payment list
  each night, so corrected or back-dated payments just work.
- `cadence` and `penalty_rule` are enums (`Cadence`, `PenaltyRule`) in the model and in GraphQL (`LoanCadenceType`:
  WEEKLY, MONTHLY; `PenaltyRuleType`: TOTAL_PRINCIPAL, PRINCIPAL_IN_ARREARS), not free text.
- Added to the GraphQL schema, additively: `Loan.cadence`, `instalmentCount`, `instalmentsInArrears`, `penaltyRule`,
  `principalInArrears` (what is late today) and `dailyPenalty` (what one more day costs); `LoanQuote.cadence`,
  `instalmentCount`; quote input `cadence`, `instalments`. The schema contract test lists them as deliberate additions.
- Removed settings that nothing read: `penalty.new_rule_effective_from`, `cadence.weeks_per_month`.
- SMS reminders use each instalment's due date. A loan not yet paid out follows a quote change to its end date too.
- The loan agreement (clauses 3 and 6) says the whole amount is due at the Due Date and charges 0.15% on principal unpaid
  after it; the per-instalment rule needs new wording that UMF approves.
- Screens follow the loan (2026-12-02): the dashboard quote editor picks weekly or monthly (months for monthly), loan terms
  show the repayment, the schedule table and the "Instalment Arrears" tab use week or month, and the waive-penalty dialog
  shows the principal in arrears and the daily penalty. The mobile loan screen words itself the same way and tells the
  borrower what is overdue and what it costs a day. Draft agreement wording (clauses 1.2, 3, 4, 6) is in the mobile app;
  UMF must approve it before release.
