# Penalty Calculation and Weekly Cadence

Source documents (copied into this repo, originally on the unmerged `umf-backend` branch `penalty-calculations-docs`):

- [penalty-calculation-docs/penalty calculations.pdf](penalty-calculation-docs/penalty%20calculations.pdf): handwritten rule from the finance system (FS). A scan, no text layer.
- [penalty-calculation-docs/quotation-penalty-and-weekly-loan-cadence.md](penalty-calculation-docs/quotation-penalty-and-weekly-loan-cadence.md): the quotation dated 2026-08-26. **Approved by UMF** (confirmed 2026-11-21); the copy here is the unsigned draft. **All values are configurable**, see [configurations-app.md](configurations-app.md).

This is a **deliberate behaviour change**, not a port. See D16 in [decisions.md](decisions.md): parity first, then this, behind a flag.

## The rule (from the PDF)

- Penalty = `0.15% per day × principal balance in arrears`.
- Only **principal** in arrears counts. Interest paid or owed is not part of the base.
- Posted every day, for as long as principal remains in arrears.
- Worked example: weekly due is 10,000 principal + 5,000 interest. Client pays 5,000 interest + 2,000 principal. Principal in arrears is 8,000. Penalty is `0.0015 × 8,000 = 12` per day until that 8,000 changes.

## Cadence (from the quotation)

- New loans are **weekly**, installments every 7 days.
- A "monthly" product is **4 weeks / 28 days / 4 installments**.
- Historical loans keep their stored terms and history. No silent recalculation.
- Day-based inputs and existing GraphQL fields keep working. New weekly concepts are added as new fields or aliases.

## What the current code does (the gap)

Current implementation: `umf-backend-jobs/late_payment_penalty.py` (101 lines, raw SQL, runs 22:00 UTC daily). It is the only place the penalty is calculated.

| Aspect | Current job | Requested rule |
|---|---|---|
| Base | Whole `loans.principal`, minus payments as they arrive | Principal **in arrears** only (due installments minus principal paid) |
| Start | Day after `loan_end_time_utc` (end of loan) | Each installment's due date, as principal falls into arrears |
| Payments | All of `amount_paid` reduces principal, so interest payments are not separated | Payment allocation order needed (interest vs principal); **UMF must supply it** |
| Cap | Stops at 90 days past end date | Quotation assumes **no cap** unless UMF says otherwise |
| Rate | `PENALTY_RATE` env, default `0.0015` | Same, configurable, 0.15% initially |
| Rounding | Total rounded **up to nearest 100** | Not specified; to be confirmed |
| Storage | One row per loan in `loans.loan_penaltys` (type `late-payment`), overwritten daily via UPDATE-then-INSERT | "Penalty ledger records" per the quotation |
| Errors | Catches everything and rolls back the whole batch | n/a (Celery task should fail loudly and retry) |
| Waivers | Not considered in the job (waivers live in `add_penalty_waiver` mutation and a migration) | Must be integrated |

Local DB sample for testing: 834 loans and 221 rows in `loans.loan_penaltys` in the `umf` database.

## Correction applied in the ported rule (2026-11-21)

The ported `LegacyPenaltyRule` already fixes one flaw of the current job: payments made on or before the due date now reduce the
base (see A31 in [autonomous-decisions.md](autonomous-decisions.md)). The other differences in the table above remain until Phase 5.

## Open business questions

Because every value is configurable (D18), these no longer block the build: each becomes a configuration value with a default that UMF sets in admin. They still need answers before the new rule is **switched on**. Record answers in [decisions.md](decisions.md).

- [x] **P1:** Quotation approved. Values must be configurable (D18).
- [ ] **P2:** Payment allocation order when a payment covers both interest and principal (the PDF example has the client paying all the interest and part of the principal, but states no order; confirm).
- [ ] **P3:** Cap on penalty days or amount. The old job has a 90-day cap; the quotation assumes none.
- [ ] **P4:** Grace period, and treatment of weekends and public holidays.
- [ ] **P5:** Rounding rule (the old job rounds the total up to the nearest 100; the PDF example gives an unrounded 12).
- [ ] **P6:** Retroactive application. Default in the quotation: **no** retroactive posting without an approved reconciliation rule and effective date.
- [ ] **P7:** Does the penalty compound or is the base only principal in arrears? (PDF says the latter. Confirm no penalty-on-penalty.)
- [ ] **P8:** Which existing loans switch to the new rule: only loans created after an effective date, or all active loans from that date?
- [ ] **P9:** Does "monthly = 4 weeks" change the interest rate applied per period? (Affects quotes in `generate_loan_quote.py`.)

## Design for Django + Celery

1. **Pure calculator** in `apps/loans/penalties/calculator.py`: takes installments, payments, rule config, and an as-of date. Returns the penalty per day. No ORM, no clock; trivially unit-tested against the PDF example and edge cases (partial payment, catch-up, full payment, waiver).
2. **Two rule implementations behind one interface:** `LegacyPenaltyRule` (faithful port of the current job, including 90-day cap and round-up-to-100) and `PrincipalArrearsRule` (new). Configuration (`penalty.base`, `penalty.effective_from`) chooses which applies. Rate, cap, rounding step, and grace days are configuration too, not constants. This keeps D10 (faithful port) and D16 (new rule) from fighting.
3. **Service** `loans.services.recalculate_penalties(loan_ids=None, as_of=None)` loads data with selectors, calls the rule, and writes ledger rows in one `transaction.atomic`. It is idempotent: re-running for the same date gives the same rows.
4. **Celery task** `loans.tasks.apply_late_payment_penalties` runs daily at 22:00 UTC (01:00 EAT, same as today) and calls the service. See [celery-jobs.md](celery-jobs.md).
5. **Cadence:** make cadence an explicit value (`weekly` | `daily`) derived from existing `loan_term_days` for legacy loans, instead of inferring it everywhere. `generate_loan_quote.py` is the main consumer.
6. **Schema:** if a new column or table is needed (cadence, per-day ledger), it must be an **additive** migration. That requires Django to own the schema first, see D3 as amended and the roadmap.
7. **Reconciliation:** before enabling the new rule, run both rules over the local `umf` data and diff penalties per loan. Differences should be explainable by the rule changes in the table above.

## Acceptance (from the quotation, section 7)

- Agreed formula produces the agreed result for full, partial, late, and catch-up payments.
- Penalties use principal arrears only, consistently across balances, APIs, waivers, and reports.
- A monthly loan creates four weekly installments over 28 days; due dates, installment rounding, and the final-installment adjustment are correct.
- Historical loans and day-based integrations still work.
- Migrations are reversible and do not alter financial history without an approved reconciliation plan.
