# Target Architecture (Django)

Status: **Proposed.** See decisions D6 to D8 and D12 to D17 in decisions.md.

## Project layout

```
umf-backend-app/                  # new repo, sibling of umf-backend
  config/
    settings/base.py, local.py, prod.py   # env-driven, no hardcoded secrets
    celery.py                             # Celery app, beat schedule (UTC)
    urls.py, asgi.py, wsgi.py
  apps/
    core/          # shared building blocks (see below)
    configurations/ # DB-backed business values with code defaults (D18); read via config.get()
    users/
    lenders/
    borrowers/
    businesses/
    forms/
    loan_applications/
    loans/
    payments/      # mtn/, airtel/, africastalking/ adapters behind one interface
    reports/
    notifications/ # FCM, Twilio, Africa's Talking SMS (shared by the API and Celery tasks)
  contract_tests/  # golden GraphQL/HTTP tests, run against BOTH Flask and Django
```

## Per-app layout and layering rules

```
apps/<domain>/
  models.py        # data only: fields, Meta (managed=False, db_table), trivial properties
  selectors.py     # read queries: optimized, reusable, return querysets/objects
  services.py      # business logic + writes; owns transaction.atomic boundaries
  graphql/
    types.py       # DjangoObjectType definitions
    queries.py     # resolvers -> selectors
    mutations.py   # validate input -> call service -> return payload
  admin.py         # Django admin; actions call services
  views.py         # (only if REST/callback endpoints)
  tasks.py         # Celery tasks: thin wrappers that call services
  tests/
```

**Rules:**

1. GraphQL resolvers, admin, and views **only** call `services` and `selectors`. They never query the ORM directly.
2. Services never import from `graphql/`. They raise domain exceptions, and the API layer maps those to the existing error shapes.
3. Celery tasks follow the same rule as resolvers: call services only, no SQL or business rules in `tasks.py`. Tasks are idempotent, take a lock to avoid overlap, and raise on failure.
4. Every list resolver uses `select_related` / `prefetch_related` or a dataloader. CI asserts query counts on hot paths.

## `apps/core`

- **Schema-aware base model.** Sets `managed = False` and maps `db_table` to `<schema>"."<table>`, reproducing BaseModel's naming rule.
- **Base mutation classes.** Create, update, and state-transition mutations with permission hooks. These remove the repetition across the 63 mutations.
- **Permissions.** Role and permission checks equivalent to `src/models/permissions` and the `src/utils/decorators.py` decorators.
- **JWT middleware.** PyJWT tokens compatible with Flask-JWT-Extended: same secret, same claims, header plus the `access_token_cookie` cookie.
- **Shared plumbing.**
  - Pagination helpers.
  - Error mapping that matches the existing GraphQL error format.
  - Postgres upsert helper.

## Security building blocks (in `apps/core`)

Required by [security-baseline.md](security-baseline.md): startup check for required environment variables, OTP and login rate limiting (Postgres, D25), per-IP GraphQL limits, query depth and root-field limits, introspection switch, `order_by` whitelist, resolver authorization with an explicit public allow-list and an audit test, shared-secret check for payment callbacks, idempotency helper for callbacks, security headers, trusted-proxy IP handling.

## Database connection

- Settings read `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, the same names Flask uses. Locally these point at the `umf` database on `localhost`; in production at the production database. No environment-specific code.
- Tests run against a **copy** of the data, never `umf` itself.
- Django-internal tables go in the `django` schema (`search_path` or database router). See D15 and Q9.

## Database mapping notes

- Start from `inspectdb` against a production-like database, then hand-clean the result.
- Use `JSONField` for JSONB columns, and `db_default` (Django 5+) for the `TIMEZONE('utc', CURRENT_TIMESTAMP)` default.
- Map enums to `TextChoices` or a custom field. Verify whether each enum is stored by **name or value** in the existing data.
- Django-internal tables go in a separate schema, for example `django`, set through the database `OPTIONS` / `search_path` or a router.

## Infrastructure mapping

| Flask | Django |
|---|---|
| Flask-Admin | Django admin, with inlines, filters, search, and actions |
| Flask-Caching (Redis) | Per-process cache for values that may be briefly stale; shared state in Postgres tables (D25) |
| `/stream` (SSE) | ASGI or `StreamingHttpResponse` |
| `/uploads` | View, or storage backend (S3) |
| Sentry Flask integration | Sentry Django and Celery integrations (off unless `SENTRY_DSN` is set) |
| `umf-backend-jobs` cron + docker run | Celery worker + one Celery beat (same image as web), SQS broker (D25), schedules in the database (D18) |
| `/stream` in-process queue | Events saved to Postgres; each open stream reads the new ones, so every web process sees every event (D25) |
| gunicorn + gevent | `uvicorn` (ASGI), needed for `/stream` |
