# Dashboard second factor (authenticator app)

**Status:** planned, not started. **Decided 2026-12-06:** authenticator app (TOTP). Not part of the production cutover.

Today the dashboard signs staff in with email and password (the backend issues an 8-hour JWT; see `security-baseline.md`, Auth and tokens). Staff can see and change loan and payment data, so a password alone is not enough in production.

## Decision

| Method | Use | Why |
|---|---|---|
| Authenticator app (TOTP) | **The second factor for staff** | No cost per login, no delivery failures, no SIM-swap risk. |
| Recovery codes | Lost phone | Shown once at enrolment; each works once. |
| Email code | Later, if wanted, as a fallback | Needs SES (production will have it). Not built first. |
| SMS | Borrowers only, not staff | Costs per message and can be intercepted by a SIM swap. |

## Design

- **Backend step:** after a correct password, the login returns "second factor needed" instead of a token. A second mutation takes that challenge and the 6-digit code, checks it, and only then issues the JWT.
- **Storage:** the TOTP secret is stored encrypted (not hashed: it must be read back to check codes). Recovery codes are stored hashed. Only lenders are Django users, so the table is small.
- **Checks:** a code is accepted once only (remember the last accepted time step), with one step of clock drift allowed either way. Wrong attempts count against the same limits as admin login (5 per account, 20 per IP per 15 minutes; Postgres-backed, D25).
- **Enrolment:** a signed-in user opens a page, scans a QR code, enters one code to confirm, and is shown their recovery codes. A superuser can reset someone's second factor (the lost-phone path when recovery codes are gone). No email flow is needed for this.
- **Switch:** a setting, off by default. Off in local development. On in staging first, then production. Once everyone has enrolled, it becomes required for all staff.
- **Django admin:** `/admin` keeps its IP allowlist. Add the same second factor to it later if staff use it day to day.
- **Staging and tests:** nothing is sent, so staging needs no change. Tests generate codes from a known secret.

## Build order

1. [ ] Backend: model, enrolment and verify mutations, recovery codes, setting (off by default). Tests: wrong code, reused code, expired code, drift, lockout, recovery code used twice, reset by a superuser.
2. [ ] Dashboard: enrolment page (QR code and recovery codes) and the code step on the login page. Tests for the request shapes against `backend.graphql`.
3. [ ] Staging: turn on, enrol the test lender, run through sign-in, lost-phone and reset.
4. [ ] Production: after the cutover is stable. Enrol every staff user, then make it required.
5. [ ] Update `security-baseline.md` (new requirement) and add the checks to the UAT list.

## Open questions

- Is the mobile app's lender sign-in affected? (Lenders may use the app as well as the dashboard; the borrower one-time SMS code stays as it is.)
- Who resets a staff member's second factor in production, and how is that person's identity checked?
