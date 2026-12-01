# Quotation: Penalty Calculations and Weekly Loan Cadence

**Prepared for:** UMF Finance Team  
**Prepared by:** UMF Backend Development  
**Quotation date:** 26 August 2026  
**Validity:** 30 days  
**Currency:** Uganda Shillings (UGX)

## 1. Executive summary

This quotation covers the implementation of the requested penalty-calculation change and the migration from a monthly loan cadence to weekly repayments, with a monthly loan represented as four weeks.

The work will be delivered with backward compatibility as a primary acceptance criterion. Existing loan records, integrations, GraphQL clients, payment history, waivers, and reporting behavior will continue to function. Historical loans will not be silently recalculated or rewritten.

## 2. Requested business rules

The implementation will support the rule in **“penalty calculations.pdf”**:

- Penalty rate: **0.15% per day**.
- Penalty base: **principal balance in arrears only**.
- Interest already paid does not form part of the penalty base.
- Penalty continues to accrue while principal remains in arrears.
- The penalty calculation must reflect partial payments and stop reducing/accruing when the relevant principal arrears are cleared.

For cadence:

- New loan schedules will be weekly, with installments due at seven-day intervals.
- A monthly loan will be represented as **four weeks / 28 days / four weekly installments**.
- Historical loans will retain their stored terms and repayment history.
- Existing day-based inputs and API fields will remain supported during the transition.

Any cap, grace period, treatment of public holidays/weekends, rounding rule, or retroactive application of penalties must be confirmed by UMF before development is finalized. The estimate assumes no penalty cap and no grace period unless UMF supplies a different policy.

## 3. Scope of work

| Workstream | Deliverables | Fee (UGX) |
|---|---|---:|
| Business-rule confirmation and technical design | Confirm penalty and cadence rules; document edge cases, rounding, dates, partial payments, and legacy behavior | 2,400,000 |
| Penalty calculation engine | Calculate daily principal-in-arrears penalties; integrate with outstanding balance, arrears, payments, waivers, status handling, and penalty ledger records | 6,000,000 |
| Weekly loan cadence | Add weekly term handling; map monthly products to four weeks; generate weekly due dates and installment amounts; preserve existing day-based behavior | 7,200,000 |
| Backward compatibility and data protection | Compatibility layer for existing inputs/outputs; safe handling of historical and active loans; migration scripts only where required; rollback plan | 4,800,000 |
| API, administration, and reporting | Update GraphQL inputs/outputs, quote and loan flows, admin visibility/waiver behavior, arrears views, and affected reports | 3,600,000 |
| Testing, UAT support, and release | Unit, integration, regression, boundary, migration, and reconciliation tests; UAT support; deployment checklist and handover notes | 4,800,000 |
| **Total professional fee** |  | **28,800,000** |

**Total quoted amount: UGX 28,800,000, excluding applicable taxes.** VAT or other statutory charges will be added where applicable.

## 4. Technical basis for the estimate

The current backend already contains loan-term fields, generated loan quotes, weekly payment schedules, arrears calculations, penalty ledger models, penalty waivers, GraphQL loan fields, and related tests. However:

- weekly schedules are currently derived from `loan_term_days`, so cadence needs to be made explicit and normalized;
- the current repayment/overdue calculations can include the full repayment base, while the requested penalty must isolate principal arrears;
- penalty records and waivers exist, but the requested daily accrual behavior must be connected to payment allocation and the loan lifecycle;
- changing the meaning of a term can affect quote generation, due dates, status transitions, payment reconciliation, reports, and client integrations.

These dependencies are included in the quoted work.

## 5. Backward-compatibility approach

The implementation will use the following approach, subject to confirmation during the design work:

1. Preserve existing database columns and accepted day-based inputs where they are used by current clients.
2. Introduce weekly cadence semantics in an additive manner, with explicit conversion for new monthly loans.
3. Keep historical loans tied to their recorded term, dates, payments, and penalty records.
4. Avoid retroactive penalty posting unless UMF explicitly approves a reconciliation rule and effective date.
5. Preserve existing GraphQL field names where possible; add fields or aliases for new weekly concepts rather than breaking existing queries.
6. Add feature/configuration controls where a staged rollout is safer than an immediate switch.
7. Reconcile sample loans before and after the change to verify principal, interest, payments, arrears, penalties, waivers, and outstanding balances.

## 6. Estimated delivery schedule

Estimated duration: **5–6 calendar weeks** from approval, access to required environments, and confirmation of the outstanding business rules.

| Phase | Indicative duration |
|---|---:|
| Rule confirmation and design | 3–4 working days |
| Penalty and cadence implementation | 2–3 weeks |
| Compatibility, API, reporting, and migration work | 1–1.5 weeks |
| QA, reconciliation, UAT, fixes, and release | 1–1.5 weeks |

The schedule assumes timely UMF feedback, access to a representative test dataset, and no major changes to the agreed business rules during implementation.

## 7. Acceptance criteria

The work will be considered complete when:

- the approved penalty formula produces the agreed result for full, partial, late, and catch-up payments;
- penalties use principal arrears only and are represented consistently in balances, APIs, waivers, and reports;
- a monthly loan creates four weekly installments over 28 days;
- weekly loans calculate correct due dates, installment rounding, final installment adjustment, and arrears;
- historical loans and existing day-based integrations continue to work;
- migrations are reversible and do not alter financial history without an approved reconciliation plan;
- automated tests and UMF-approved UAT scenarios pass;
- release notes and operational handover documentation are provided.

## 8. Assumptions and exclusions

This quotation assumes:

- the 0.15% rate is configurable, but the initial production value is 0.15% per day;
- penalties are posted or calculated by the existing backend/application process, not by a new external collections platform;
- UMF will provide the authoritative payment-allocation order where a payment covers both interest and principal;
- no redesign of the borrower mobile application is included, except backend API/schema support required by the change;
- no new third-party integrations, infrastructure, or SMS templates are required;
- production database administration, hosting charges, and statutory audit/reconciliation services are excluded;
- extensive historical data correction or backdated penalty recalculation will be separately estimated if requested.

## 9. Payment terms

- **40%** on approval and commencement: UGX 11,520,000
- **40%** on delivery to UAT: UGX 11,520,000
- **20%** on production release and handover: UGX 5,760,000

Payment terms: due within 14 days of invoice. Any work outside the scope above will require written approval and may be quoted separately.

## 10. Approval

Approval of this quotation authorizes the design and implementation work described above and confirms that UMF will nominate a finance/product representative to approve the penalty and cadence rules, test scenarios, and UAT results.

### For UMF — client approval

**Authorized representative:** ______________________________  
**Name / title:** ____________________________________________  
**Signature:** ______________________________________________  
**Date:** ___________________________________________________

### For the implementation provider — acceptance

**Authorized representative:** ______________________________  
**Name / title:** ____________________________________________  
**Signature:** ______________________________________________  
**Date:** ___________________________________________________
