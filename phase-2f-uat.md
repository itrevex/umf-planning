# Phase 2f UAT: Payments, provider callbacks, disbursement, collection alerts

Date run: 2026-11-21. Plan: [phase-2f-plan.md](phase-2f-plan.md). Result: **all items passed.** No money moved and no
real person was messaged at any point: the payment provider and SMS were the console versions (D20); the live Airtel and MTN
code was run only against fake HTTP sessions.

## A. Automated

| # | Check | Result |
|---|---|---|
| A1 | Whole suite | ✅ 430 tests, 98.79% coverage (gate 95%) |
| A2 | Schema guard: `collect`, `manualCollection`, `disburseLoan`, `airtelWalletBalance` match the contract exactly | ✅ |
| A3 | The **19 callback cases recorded from the old backend** replayed against Django, in tests and **live against the running server** (`python -m contract_tests callbacks`) | ✅ 19 of 19 both ways |
| A4 | Providers: network by number prefix (6 MTN/Airtel accepted, 5 refused), console provider prints and calls nothing, token reuse and refresh before expiry, Airtel collection and payout request shapes (last 9 digits, amounts, ids), unreadable answers, wallet balance cached and refreshable, MTN collection, MTN payout refused | ✅ 19 tests |
| A5 | Collections: asks the provider and records a pending collection; crediting records balances before and after; **a collection is credited only once** (also enforced by the database); paid in full closes the loan, application and quotes; overpayment carried to the next loan once | ✅ |
| A6 | Callbacks: success credits, failure tells the borrower, unknown transaction kept for follow-up, malformed bodies refused (400), optional double-check with Airtel before trusting a success, events carry ids and status only, a broken event stream never fails a payment | ✅ |
| A7 | Disbursement: paid out with the real one-time code; every rule refuses before money moves (no quote, no limit, above limit, terms not accepted, already paid, wrong stage, branch, permission); MTN numbers refused and the loan marked failed; a failed payout can be retried as a new loan; dry run pays nothing; overpayment credit applied | ✅ 12 tests |
| A8 | **The old fixed code `6123` and any wrong code are refused**; a code works once and only for its own lender; rule refusals do not use the code up | ✅ |
| A9 | Collection alerts: wording of every message unchanged from the old job (7 variants checked word for word), reminder days and help line from configuration, nothing for paid, inactive or unstarted loans, SMS printed to the terminal, records kept, never repeated the same day, borrower's own phone as fallback | ✅ |
| A10 | All six daily jobs are now scheduled from configuration (22:00 penalty, 22:05 reactivate, 22:10 status, 22:12 auto-decline, 22:15 alerts, 22:20 expiry off) | ✅ |

## B. Manual / live

| # | Step | Result |
|---|---|---|
| B1 | Local server with a shared secret: the 19 recorded callback cases | ✅ 19 cases, 0 failed |
| B2 | Wrong secret on `/airtel_collect` | ✅ 401 |

## C. For your review (A32)

1. **`disburseLoan` no longer accepts the fixed code `6123`.** It needs the one-time code sent to the lender's own phone.
   **The dashboard must call `requestLenderOtp` before `disburseLoan`**, otherwise staff will be refused. Check how the
   dashboard collects the code today. Whether to tell UMF that the old check was weak is your call.
2. Payment callbacks that fail inside the system now return an error so Airtel retries (the old app swallowed them and
   answered "success", losing the payment silently); the credit is safe to repeat.
3. MTN collections are asked for, but the old app never processed MTN's callback either, so an MTN payment is never credited
   automatically. Please confirm whether MTN collections are used in production before cutover.
4. New environment variables: `PAYMENTS_BACKEND` (`console` locally, `live` in production), `AIRTEL_API_BASE_URL`,
   `AIRTEL_API_GRANT_TYPE`, `MTN_API_BASE_URL`, `MTN_OCP_APIM_SUBSCRIPTION_KEY_COLLECTIONS`, `MTN_API_USER`, `MTN_API_KEY`,
   `DISBURSEMENT_DRY_RUN`; the Airtel client id, secret and PIN stay required in production.
5. The reminder days defaults changed to match the old job (21, 7, 3 and 0 days before; overdue notices after 1, 3, 7, 14,
   21, 30, 40, 43, 45, 65, 80, 90 days); the old job could not run (it queried a table that does not exist), so reminders may not
   have been sent for a long time. Turning the job on will start them.
