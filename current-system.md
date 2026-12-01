# Current System Inventory (umf-backend, Flask)

Snapshot first taken on 2026-11-14, updated 2026-11-21 to `master` at commit `3e3cc87`. That commit includes the `security-hardening` work (see [security-baseline.md](security-baseline.md)); the earlier snapshot commit `2bde321` no longer resolves in the repo. The inventory below predates the hardening in places (for example it lists `/environment` and `/sentry-debug`, which no longer exist in production, and health details moved to `/healthcheck/details`).

## Stack

- Flask 3.1 and gunicorn with gevent
- SQLAlchemy 1.4 and Flask-SQLAlchemy 3.0, with Alembic via Flask-Migrate (72 migrations)
- PostgreSQL (psycopg2 / pg8000)
- GraphQL: graphene 2.1.9, graphene-sqlalchemy 2.3, Flask-GraphQL 2.0
- Auth: Flask-JWT-Extended 4.7, with tokens in **headers and cookies** (`access_token_cookie`) and cookie CSRF disabled
- Admin: Flask-Admin 1.6 (`src/view/admin.py`, ~650 lines)
- Cache: Flask-Caching on Redis
- Integrations:
  - Firebase (FCM, using `umf-loan-app-prod-service.json`)
  - Sentry
  - AWS S3 (boto3)
  - Google Cloud Storage and Firestore
  - Twilio
  - Africa's Talking
  - MTN and Airtel mobile money

## Size

- `src/` has about 13k lines of Python. `tests/` has about 12k lines across 55 test files, plus the security tests added since (713 tests in total on `master`).
- Only **3 test files** hit `/graphql` or `schema.execute`. Most tests are unit tests with mocks.

## HTTP surface

**GraphQL**, at `/graphql` (GraphiQL is enabled when `DEBUG` is set). The root schema is in `src/schema.py`.

- Query mixins: Borrower, LoanApplication, Forms, Business, Photo, Loan, Role, Lender, Portfolio, App, Collections, Disbursement, Validation, Reports, plus a `test` field.
- There are about 63 mutation classes and 31 `SQLAlchemyObjectType`s.

**Non-GraphQL routes**, all in `app.py`:

| Route | Methods | Purpose |
|---|---|---|
| `/login` | GET, POST | Admin login (sets the JWT cookie) |
| `/logout` | GET, POST | Admin logout |
| `/healthcheck` | GET | Returns only `{"status":"success"}` |
| `/healthcheck/details` | GET | CPU, memory, disk; needs lender token with `view_dashboard` |
| `/environment` | GET | Environment dump (**removed in prod**; do not port) |
| `/_status/healthz` | GET | Readiness |
| `/mtn_collect` | GET, POST | MTN collection callback |
| `/airtel_collect` | POST | Airtel collection callback |
| `/airtel` | GET, POST | Airtel callback |
| `/mtn_disburse` | GET, POST | MTN disbursement callback |
| `/stream` | GET | Server-sent events |
| `/africaistalking` | GET, POST | Africa's Talking callback |
| `/sentry-debug` | GET | Sentry test (**removed in prod**; do not port) |
| `/uploads/<path:filename>` | GET, PUT | File uploads |

> TODO (Phase 0): confirm the full list of `add_url_rule` entries in `app.py`, around line 185, and in the admin views.

## Database

- There are about 48 models in `src/models/`. All inherit from `BaseModel` (`src/models/base_model.py`).
- **Conventions in BaseModel:**
  - `id`: BigInteger primary key.
  - `created_at_utc`: DateTime with `server_default=TIMEZONE('utc', CURRENT_TIMESTAMP)`.
  - `__tablename__`: CamelCase class name converted to snake_case, plus `s`.
  - `__table_args__`: `{"schema": cls._schema(), "extend_existing": True}`.
- **Postgres schemas**, with the number of models in each:

  | Schema | Models |
  |---|---|
  | `loans` | 17 |
  | `users` | 11 |
  | `forms` | 6 |
  | `payments` | 6 |
  | `businesses` | 4 |
  | `app` | 3 |
  | `public` | 1 |

- Column types to preserve: JSONB (13 uses), mutable JSON (12), enums, Numeric.
- Postgres upsert (`insert ... on_conflict`) is used in `base_model.py`.
- There are about 180 `db.session` and `.query` call sites. The business logic lives in `src/models/<domain>/__init__.py` and in the utils modules.

## Heaviest logic modules (port with care)

| Module | Lines |
|---|---|
| `src/models/loan_application/__init__.py` | 659 |
| `src/models/loan/__init__.py` | 627 |
| `src/models/reports/__init__.py` | 602 |
| `src/models/loan_application/loan_application_object.py` | 341 |
| `src/models/borrowers/__init__.py` | 275 |
| `src/models/loan_application/utils/generate_loan_quote.py` | 265 |
| `src/models/loan/loan_schema_object.py` | 248 |
| `src/utils/categorize_business.py` | 187 |
| `src/models/collections/collection_utils.py` | 176 |
| `src/models/lenders/mutations/disburse_loan.py` | 168 |

## Other writers and consumers of the same database / API

- **`umf-backend-jobs`** (to be replaced by Celery, see [celery-jobs.md](celery-jobs.md)) writes to the **same DB** with raw `psycopg2` SQL, about 1,050 lines in total:
  - `transition_loan_statuses.py`
  - `late_payment_penalty.py`
  - `collections_alert.py`
  - `reactivate_borrowers.py`
  - `expire_loan_applications.py`
  - `auto_decline_submitted_for_dismissal.py`
  - Shared `libs/`: config, connection, logger, SMS service, phone formatting. Only 3 test files.
  - `late_payment_penalty.py` is the only implementation of the penalty calculation (details in [penalty-and-cadence.md](penalty-and-cadence.md)).
- **`umf-dashboard`** and **`umf_mobile`** are GraphQL consumers. Their queries are the real contract.

## Maintenance scripts

- `reload_forms_data.py --reset` regenerates the forms data.
- `commands/generate_schema.py` regenerates the frontend schema.
- `form_files/` holds form templates. `uploads/` holds uploaded assets.

## Databases

- **Local:** Postgres on `localhost:5432`, database `umf`, user `postgres` (per `umf-backend/local.env`). Schemas: `app` (3 tables), `businesses` (3), `dbt` (1), `forms` (6), `loans` (17), `payments` (6), `public` (1), `users` (12). Alembic revision `b3d5f7a9c1e2` (72 migration files). It contains data (for example 834 loans, 221 penalty rows). `users` has 12 tables where the Flask models account for 11, and `dbt` is not a Flask schema; check both with `inspectdb` in Phase 1.
- **Production:** the existing production database, reached with the same `DB_*` variables. The Django app connects the same way in both places (D15).
- Env files hold credentials; do not copy values into planning docs.
