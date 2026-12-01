# Security Baseline the Django App Must Meet

The Flask `master` branch (HEAD `3e3cc87`) already includes the `security-hardening` work (8 phases plus pipeline wiring, 713 tests). The Django app replaces it, so **every behaviour below is a requirement**, not a nice-to-have. Shipping a Django app that is less secure than the Flask app it replaces would be a regression.

Sources in `umf-backend/`: `README_security_deploy.md`, `UAT_security_checks.md`, `tests/security/`, `tests/models/test_authz_audit.py`, `tests/models/test_order_by_safety.py`.

The UAT checklist (`UAT_security_checks.md`, 487 lines) is **reusable as the acceptance suite**: it is written as curl commands with expected results, so it can be pointed at the Django host unchanged. Add it to the contract tests.

## Requirements checklist

### Startup and secrets (D11)
- [ ] Refuse to start in production if any required variable is missing: `JWT_SECRET`, `SECRET_KEY`, `WTF_CSRF_SECRET_KEY` (Django's CSRF replaces this, keep the check meaningful), `AFRICA_IS_TALKING_API_KEY`, `CALLBACK_SHARED_SECRET`, `AIRTEL_API_CLIENT_ID`, `AIRTEL_API_SECRET_KEY`, `AIRTEL_ENCRYPTED_PIN`, and one Firebase credential source.
- [ ] Firebase key via `FIREBASE_CREDENTIALS_B64` (preferred), `FIREBASE_CREDENTIALS_JSON`, or `FIREBASE_CREDENTIALS_PATH`. The key file is never in git or the image.
- [ ] Sentry is **off** unless `SENTRY_DSN` is set.
- [ ] Container runs as a non-root user.
- [ ] Anything that adds env vars must also be wired through the deploy pipeline. Flask has a test that fails if the pipeline stops writing a required variable (`tests/security/test_deploy_workflow.py`). Keep an equivalent.
- [ ] Production and staging both count as "production" for these checks.

### Auth and tokens (D8)
- [ ] JWT accepted and issued compatibly with Flask-JWT-Extended (claims, header, `access_token_cookie`).
- [ ] Lender tokens last 8 hours (`LENDER_TOKEN_TIMEOUT_HRS`), borrower tokens 720 hours (`BORROWER_TOKEN_TIMEOUT_HRS`).
- [ ] Auth cookies are `Secure` in production.
- [ ] Cross-origin cookie-authenticated writes are blocked (the dashboard uses a bearer header and must not be affected).
- [ ] Token revocation lives in Postgres (D25).
- [ ] Play Store reviewer login (fixed code `000000`) only when `PLAY_STORE_TEST_LOGIN_ENABLED=true`; default off.

### OTP and login abuse limits (Postgres-backed, D25)

One-time codes are stored hashed. Counts are changed by a single atomic upsert, and a code's row is locked while it is checked.

- [ ] OTP valid 10 minutes (`OTP_TIMEOUT=600`), single use.
- [ ] 5 wrong attempts locks the phone (`OTP_MAX_VERIFY_ATTEMPTS`).
- [ ] 3 sends per phone per 15 minutes (`OTP_MAX_SENDS` / `OTP_SEND_WINDOW`).
- [ ] Admin login: 5 failed attempts per account and 20 per IP per 15 minutes.
- [ ] Per-IP GraphQL limits (`GLOBAL_LIMIT`, `OPERATION_LIMITS` in `src/api/graphql_limits.py`). Deliberately generous because mobile users share carrier NAT IPs.
- [ ] `TRUSTED_PROXY_COUNT` (default 1) controls which forwarded IP is trusted.

### GraphQL
- [ ] Introspection **off** in production (`ALLOW_INTROSPECTION`, default false): `{__schema{...}}` returns 400. This affects Phase 0: dump the SDL from code, not from a production endpoint.
- [ ] Query depth limit 15 and root-field limit 10 (`GRAPHQL_MAX_DEPTH`, `GRAPHQL_MAX_ROOT_FIELDS`). All ~100 current dashboard and mobile queries pass these.
- [ ] No injectable `order_by`: sort fields are whitelisted per type (see `tests/models/test_order_by_safety.py`).
- [ ] **Authorization on every resolver.** `borrowers` needs `view_loan_applications`; `loanPayments` needs `view_loan`; `borrower(id)` and `business(id)` only for the owner or a lender (helper: `src/utils/ownership.py`). The public resolvers are an explicit allow-list (login/OTP flow, feature flags, form definitions) and a test fails if an undecorated resolver is added. **Port that audit test** so it covers the Django schema.
- [ ] `fileUploadUrl` needs a valid token; extension is one of `png jpg jpeg webp pdf`; borrowers only for their own phone; the presigned URL pins `Content-Type`.

### HTTP surface
- [ ] `/healthcheck` returns exactly `{"status":"success"}` with no system details; `/healthcheck/details` requires a lender token with `view_dashboard`.
- [ ] `/environment` and `/sentry-debug` do not exist in production (404). Do not port them.
- [ ] Security headers: `X-Content-Type-Options`, `X-Frame-Options`, `Strict-Transport-Security`.
- [ ] `/stream` events carry only transaction id and status (no message text or amounts). `STREAM_REQUIRE_AUTH` toggle, `MAX_STREAMS` (200), `STREAM_POLL_SECONDS` (15).

### Payment callbacks
- [ ] `/airtel`, `/airtel_collect`, `/mtn_collect`, `/mtn_disburse`, `/africaistalking` return 401 without the shared secret. Secret accepted as `X-Callback-Secret` header (preferred) or `?token=` query parameter. The provider callback URLs are already registered with `?token=`, so **keep accepting both**.
- [ ] Callbacks are **idempotent**: replaying an Airtel callback credits the loan once.
- [ ] Optional `AIRTEL_VERIFY_CALLBACK_STATUS` (off by default): asks Airtel for the transaction status before crediting. Flask never verified this against Airtel's real API, so port it as-is, off by default, and test in UAT first.

## Improvements the rebuild can make (output-neutral)

These are the "Not fixed here" follow-ups from `README_security_deploy.md`. Starting fresh on current versions fixes some of them for free.

| Follow-up in Flask | Django plan |
|---|---|
| 25 vulnerable dependencies (`pyjwt`, `aiohttp`, `werkzeug`, `flask`, `requests`, `cryptography`, `urllib3`) | New app starts on current releases. Run `pip-audit` in CI. |
| `Flask-GraphQL` and `graphene` 2.x unmaintained | graphene-django 3 (D7) |
| `/stream` uses an in-process queue shared by 4 workers, so events reach only one worker | Events saved to Postgres, read by every web process (D25) |
| S3 presigned PUT cannot enforce a size limit | Presigned POST with `content-length-range` needs a **mobile app change**; track separately, do not block parity |
| Dashboard keeps its token in `localStorage` | Out of scope for parity; consider httpOnly cookies after cutover |
| `k8s/main.yaml` port 8000 vs gunicorn 8001 | Resolve in the new deploy config |

## Deploy and cutover implications

- **Do not rotate `JWT_SECRET` at cutover.** Rotating it logs out every borrower and lender (and spikes OTP SMS cost). The Django app must use the **same** `JWT_SECRET` as Flask so tokens survive the switch (R6). Rotate separately, off-peak.
- **Provider callback URLs and secrets** stay the same, so providers need no change at cutover.
- The role/permission SQL check in `README_security_deploy.md` section 6 should be re-run against the DB the Django app will use (roles that can open a loan application but not view its payments).
- Business values (pricing, penalties, reminders) are no longer env variables (D18), so they are not in the required-variable list. Security limits and switches deliberately stay in env.
- Django adds its own CSRF and `SecurityMiddleware`; configure them to match the behaviours above, not replace them.
