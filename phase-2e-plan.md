# Phase 2e plan: Loans, balances, penalties and the status jobs

Re-sliced after reading the Flask code: portfolio, branch targets and public holidays belong to the reports domain and
move to slice 2g; the payment *types* a loan shows (collections, disbursement, loan payments) are built here, while the
mutations that create payments stay in 2f.

1. Loan account figures on the model (`amount due`, `outstanding balance`, weekly schedule, arrears, days late). Reading
   never writes (Flask's `status` property wrote on every read).
2. `LoanObject` and its payment types; `loans` (status, branch, weekly arrears, `totalCount`, database paging), `loan`,
   `activeLoan`, `mostRecentPaidUpLoan`, `loanPayments`; the relations on applications, quotes and businesses.
3. `waivePenalty`, `reduceLoanQuote`, `reborrowerQuote`.
4. **Penalty job** `loans.apply_late_payment_penalties` (22:00): `LegacyPenaltyRule`, an exact port, plus the configuration
   keys; the new rule stays for Phase 5 (D16).
5. **Status job** `loans.transition_loan_statuses` (22:10).
6. Proof: golden answers (including the 834-loan `AllLoans`), parity runs of both jobs against the legacy jobs on the same data.
