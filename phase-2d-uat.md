# Phase 2d UAT: Loan applications, quotes, staff workflow, expiry and auto-decline

Date run: 2026-11-21. Plan: [phase-2d-plan.md](phase-2d-plan.md). Result: **all items passed**, with one data-integrity bug
found and fixed along the way (section C).

## A. Automated

| # | Check | Result |
|---|---|---|
| A1 | Whole suite | ✅ 290 tests, 99.08% coverage (gate 95%) |
| A2 | Schema guard: 7 queries, 16 mutations and every new type, enum and input match the contract exactly; the only missing members are the `loan` relations (slice 2e) | ✅ |
| A3 | Borrower screens `ActiveLoanApplicationStage`, `CurrentLoanQuote`, `AcceptedTermsQuery`, `ResubmitItems` equal Flask's recordings on the imported data | ✅ (after the timestamp fix) |
| A4 | Pricing: hand-calculated quotes (principal from revenue and weekly payment, clamps, slashed vs proposed, interest, fixed fees, disbursement, expiry, due date skipping weekends and holidays, growth) and values read from configuration with effective dates | ✅ 11 cases |
| A5 | Sign-up in one call gives profile, business, application and quote (640,000 with production pricing: interest 67,200, fee 6,000, receives 566,800); calling again returns the same quote | ✅ |
| A6 | Borrower flow: request a smaller quote, "cannot ask for more than you qualify for", minimum applies, one active quote, accept terms, move stage, E1002/E1003/E1004/E1006/E1008/E1011/E1015 | ✅ |
| A7 | Staff list: database paging with cursors, `totalCount`, stage and branch filters, sort, fixed query count for 25 applications with all relations | ✅ ≤ 22 queries |
| A8 | Branch scope on read and on every staff action; no-branch applications fall back to the business's branch; Sir Apollo rule | ✅ |
| A9 | Stage moves: history rows, current stage, officers (mover for the stage and the next review stage), decline closes, reopening restores the application and latest quote, paid-out applications only accept `disbursed` | ✅ |
| A10 | Notes: comment, contact attempt, visit attempt, category (one per application), branch, officer change, searching by phone, business, borrower, profile matches | ✅ |
| A11 | Ask for photos again: one open request per photo, stage `resubmitting`, push message printed to the terminal | ✅ |
| A12 | Staff change a quote: new figures, borrower must accept again, borrower messaged, an unpaid loan follows the new terms | ✅ |
| A13 | Expiry job (off by default) and auto-decline job: only the right applications, quotes close, safe to run twice | ✅ |

## B. Manual / live (local server, imported sanitized data)

| # | Step | Result |
|---|---|---|
| B1 | `loanApplications(first: 25, stages: [FINAL_REVIEW])` with nested quote, comments, business, borrower, officer | ✅ 38 to 150 ms (Flask: over 60 s for the dashboard's list queries) |
| B2 | 100 rows with `totalCount` | ✅ 64 ms |

## C. Findings for you

1. **Timestamps were shifted 3 hours by my import** (the new columns are timezone-aware, the server ran in Kampala time).
   Found by the golden comparison, fixed (`SET LOCAL TIME ZONE 'UTC'`), and the import now fails if any quote, loan or
   borrower time differs from the old data. The earlier "rebuild" UAT confirmed counts and money totals but not times. Any
   database imported before this fix must be re-imported (the local ones were).
2. **Officer and stage history reinterpretation (the side-agent note) was checked against the data**: 0 differences in 17,265
   officer assignments; details and the cutover task are in A29. The same checks now run inside the import.
3. A29 lists the decisions to review: branch scope on all staff actions, the 1,000-row page limit, the expiry job staying
   off, `currentStage` fixed, due dates using the holiday table.

## D. Not in this slice

`loan` on applications and quotes, `reduceLoanQuote`, `reborrowerQuote` (slice 2e); `loanOfficers` and reports (2g).
