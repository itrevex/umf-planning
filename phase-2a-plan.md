# Phase 2a Plan: GraphQL Foundation and Authentication

Phase 2 ("port by domain") is too large to plan as one unit: the Flask schema has **54 mutations and 43 queries**. It is split into slices, each with its own plan, tests, and UAT. This is slice **2a**; the rest are listed in [roadmap.md](roadmap.md) and in "Next slices" below.

## Goal

A working `/graphql` endpoint on graphene-django 3 with the security behaviour of hardened Flask, JWT compatible with Flask-JWT-Extended, and the users and authentication domain on top of it, verified against the golden recordings from Flask.

## Deliverables

| # | Deliverable | Notes |
|---|---|---|
| 1 | `apps/core/errors.py`: the E1xxx, E2xxx, and not-found errors, same codes and messages | Ported from `src/exceptions` |
| 2 | `apps/core/phone.py`: `format_phone_number` | Exact port; digits only, country code 256 |
| 3 | `apps/api/tokens.py`: issue and verify JWTs compatible with Flask-JWT-Extended (HS256, same claims), from header or `access_token_cookie`; revocation list in Redis | Tested against the captured sample tokens |
| 4 | `apps/api/decorators.py`: `auth_required`, `has_permission` with the same messages ("Authentication required", "Permission denied. ...") | |
| 5 | `apps/api/limits.py`: query depth, root-field count, introspection switch | Same limits and messages as Flask (400) |
| 6 | `apps/api/views.py`: `/graphql` view with per-IP rate limits (global and per sensitive operation, 429 + `Retry-After`) and the cross-site cookie-write guard (403) | Uses the Redis throttle from Phase 1 |
| 7 | `apps/api/otp.py`: OTP service (send limits, verify attempt lock, single use, dev and Play Store codes) over the notifications backends | Port of `AuthCode`; local SMS prints to the terminal (D20) |
| 8 | Users GraphQL: types `LenderObject`, `RoleObject`; queries `lender`, `lenders`, `roles`; mutations `emailPasswordLogin`, `updateLenderPassword`, `requestLenderOtp`, `verifyLenderOtp`, `requestBorrowerOtp`, `verifyBorrowerOtp`, `verifyBorrowerToken` | Layered: selectors, services, thin GraphQL |
| 9 | Contract tests: the three golden dashboard queries for this slice reproduce Flask's recorded response byte for byte (after volatile keys), against the test copy of the data | `CurrentLender`, `GetRoles`, `GetAllUser` |
| 10 | Security tests from `security-baseline.md` that belong to this slice | See below |

## Faithful quirks to keep (decision D10)

- `LenderObject.phoneNumber` replaces every `256` in the stored number with `0`.
- `LenderObject.permissions` lists a permission once **per role** that grants it (duplicates are kept).
- `emailPasswordLogin` issues a token **without** roles or permissions claims; Flask's `/login` includes them. Both stay as they are.
- OTP: 10 minute validity, 5 wrong tries locks the phone, 3 sends per 15 minutes per phone; a correct code is single use.

## Out of scope for 2a

Borrower, business, form, loan, payment, report types and operations (later slices). The SDL diff will therefore show those as missing; the tracked metric is the number of contract operations implemented (see UAT).

## Next slices

2b forms and validations; 2c borrowers, businesses, photos (+ `reactivate_borrowers` task); 2d loan applications and quotes (+ expiry and auto-decline tasks); 2e loans and portfolio (+ transition and penalty tasks); 2f payments, callbacks, disbursement, collection alerts task; 2g reports, app config, `/stream`, `/uploads`, `/reports/export`.

## Exit criteria

UAT in `phase-2a-uat.md`: tests at least 95% coverage; golden comparisons pass; sample Flask tokens accepted; limits and guards behave as in Flask; manual API checks with curl against the running Django server using the sanitized data.
