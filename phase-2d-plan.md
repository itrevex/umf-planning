# Phase 2d plan: Loan applications, quotes and their workflow

Builds on the new models (D21 to D23). The golden comparison for the heavy dashboard queries needs `LoanObject`
(slice 2e), so 2d is proven by behaviour tests, the schema guard, and the pricing formulas; the golden recordings that
include `loan { ... }` are compared in 2e.

## Order of work

1. **Pricing engine** (`apps/loans/pricing.py`): the quote calculation as pure, configuration-driven code. Every value
   (interest, fees, min and max, term, quote age, growth) is read from the configurations app (D18). Due date skips
   weekends and the days in the `public_holidays` table (Flask compared a timestamp with midnight, so holidays never
   matched; recorded as a fix).
2. **Quote and application services** (`apps/loans/services.py`): create/update application, request, reduce and staff
   update of a quote, accept terms, register borrower (sign-up in one call), the borrower progress stage.
3. **Staff workflow services**: stage changes (with the rules Flask enforces), officers, category, branch, comments,
   contact and visit attempts, photo resubmission requests.
4. **Reads**: borrower views (`borrowerLoanApplication`, `loanQuote`, `activeLoanApplicationStage`, `resubmissions`);
   staff views (`loanApplications` with stage and branch filters and `totalCount`, `loanApplication` with branch
   scope, `searchLoanApplications`, `profileMatches`, `loanOfficers`); relations on `LenderObject` and `BusinessObject`
   that were pending. All lists load their relations in a fixed number of queries.
5. **Jobs**: `expire_loan_applications` and `auto_decline_submitted_for_dismissal` as Celery tasks. The legacy expiry job
   could not run (stage `expired` violated a database check; the new schema has no such constraint, so it can).
6. Tests (95%+), UAT document, decisions recorded as A29.

## Not in this slice

`loan` on `LoanApplicationObject`, loan payments and disbursement (2e, 2f); the reports (2g).
