# Phase 2e UAT: Loans, balances, penalties, status and penalty jobs

Date run: 2026-11-21. Plan: [phase-2e-plan.md](phase-2e-plan.md). Result: **all items passed**; one deliberate difference
from the old job is listed in section C.

## A. Automated

| # | Check | Result |
|---|---|---|
| A1 | Whole suite | ✅ 341 tests, 98.92% coverage (gate 95%) |
| A2 | Schema guard: 5 queries, 3 mutations, every loan and payment type; **nothing is pending any more** (the whole contract schema is now present for what is built) | ✅ |
| A3 | Flask's recorded answers, compared at the moment they were recorded: `AllLoans` (**834 loans, 477 KB**, with balances, arrears, penalties, weekly schedules), `GetLoanApplication`, `LoanPaymentsQuery`, `ProfileMatchesQuery`, `LoanQuery`, `MostRecentPaidUpLoan` | ✅ identical. `AllLoans` takes **1.0 s here, 29.6 s in Flask** |
| A4 | Loan account figures worked out by hand (debt for new and old style loans, penalties and waivers, weekly instalments `1,000,000 / 9 weeks`, carry-over, overdue, weeks in arrears, days late/to go) | ✅ |
| A5 | Loan list: status and branch filters, branch scope, weekly-arrears filter, `totalCount`, cursor paging in the database, ≤ 30 queries for 25 loans with payments, penalties, waivers, quote, disbursement, collections | ✅ |
| A6 | Status rules (12 cases, including the Kampala-day rule and the 90-day write-off), only active loans move, nothing moves twice, history rows recorded | ✅ |
| A7 | Penalty rule: day-by-day principal, **payments made before the due date now count (fix, A31)**, cap, rounding, rate and cap from configuration, repeatable runs (overwrite, never add), other rules refuse until Phase 5 | ✅ |
| A8 | Repeat borrowers: reduce the offer (never above it, never below the minimum), the locked-stage and already-has-a-loan rules, a bigger offer on the next loan (last offer + growth), same final reviewer, no duplicates | ✅ |
| A9 | Waive a penalty (never more than charged); permissions on every operation | ✅ |

## B. Parity against the legacy jobs (same data, run on 2026-11-21)

| Job | Old result | New result |
|---|---|---|
| Status transition (22:10) | 33 loans moved | **33 moved; every loan's status identical (0 differences)** |
| Late-payment penalty (22:00) | 255 loans penalised, total 13,367,527.50 | **same 255 loans, total 12,177,627.50: 164 amounts identical, 91 lower (total −1,189,900)** for the two intended reasons in section C |

## C. Findings for you: two deliberate corrections to the old penalty job

1. **Early payments now count (fix, A31).** The old job only subtracted payments made *after* the due date, so a borrower who
   paid 900,000 of 1,000,000 early and missed the last 100,000 was charged 0.15% a day on the whole 1,000,000. Now only the
   100,000 in arrears is charged. On the sanitized copy this changes **36 of 255 loans, 1,183,600 in total** (the largest
   cut is 202,800).
2. **The rate is exact.** The old job built its rate from the float `0.0015`, slightly larger than 0.15%, which added 100 to
   any penalty that was an exact multiple of 100 (81 loans, 100 each). The exact rate is used. Proof the algorithm is
   otherwise an exact port: with the float rate and without fix 1, the new job gives 0 differences.

Customers' stored penalties will drop by these amounts at the first run after cutover. Staff may want to know before then.
Run the same comparison on the real data (both rules are in the code) to see the real numbers.

## D. Not in this slice

Payments, callbacks and disbursement, collection alerts (2f); reports, portfolio, branch targets, holidays, `/stream`,
uploads (2g).
