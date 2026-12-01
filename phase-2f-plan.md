# Phase 2f plan: Payments, provider callbacks, disbursement and collection alerts

Money rules for this slice (security baseline and D20): **nothing in local or test environments can move money or message
a real person.** A payment provider is chosen by `PAYMENTS_BACKEND`: `console` (default locally and in tests; accepts every
request and prints it) or `live` (Airtel and MTN over HTTP, built here but only exercised against a fake HTTP session).

1. **Providers** (`apps/payments/providers`): Airtel collect, disburse, transaction status, wallet balance; MTN collect
   (disbursement stays off, as in Flask); a console provider; token caching with expiry (the old MTN code cached a token forever).
2. **One place that credits a payment** (`credit_collection`): idempotent (a collection is credited once however often the
   provider calls back; enforced by the database), records balances before and after, closes the loan, application and quotes when
   paid in full, tells the borrower, publishes an event for the live `/stream` (2g).
3. **Mutations and queries:** `collect` (borrower pays by mobile money), `manualCollection` (staff record a payment),
   `disburseLoan` (OTP, limits, loan creation, payout, status, SMS and push), `airtelWalletBalance`.
4. **Provider callbacks over HTTP** (`/mtn_collect`, `/airtel_collect`, `/airtel`, `/mtn_disburse`, `/africaistalking`) with
   the shared-secret check; replayed with the 19 recorded cases.
5. **Collection alert job** (22:15): reuses the loan figures instead of re-implementing them in SQL; the old job queried a
   table that does not exist, so it could not have run (A9).
6. Tests (95%+), UAT, decisions A32.

Security finding to fix on the way (A32): `disburseLoan` in Flask accepts a **fixed code `6123`** instead of checking the
one-time code sent to the lender.
