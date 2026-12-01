# Phase 2c UAT: Borrowers, businesses, photos, devices, push tokens, reactivation job

Date run: 2026-11-21. Result: **all items passed.**

## A. Automated

| # | Check | Result |
|---|---|---|
| A1 | Whole suite | ✅ 250 tests, 99.18% coverage (gate 95%) |
| A2 | `UserProfileQuery` (borrower, next of kin, photos, business, photo urls), `Feature`, `LocalNotification` match Flask's recorded answers on the imported data | ✅ |
| A3 | Schema guard: 11 new queries, 10 new mutations, every enum and input match the contract exactly | ✅ |
| A4 | A list of 25 borrowers with kin, photos and business costs a fixed number of queries (≤ 12) | ✅ |
| A5 | Sign-up: a token with no account creates the profile; enums map to the stored texts; mobile money number marks the phone verified; sign-up twice updates; phone must equal the token's (E2002); date of birth required for a new profile | ✅ |
| A6 | Business: create/update with transaction figures and photos; one per borrower; only the owner may update (E1006); staff update records who; permissions enforced | ✅ |
| A7 | Reading photos never writes; photo placeholders for missing types; urls newest first | ✅ |
| A8 | Staff review photos (unknown ids skipped); staff correct a borrower from a loan application (E1011) | ✅ |
| A9 | Photos resubmitted: requested photos close their requests, the application becomes `resubmitted` with history, and is reopened | ✅ |
| A10 | Reactivation task: only applications declined longer ago than the configured cool-off; their quotes close; second run changes nothing | ✅ |
| A11 | Push to a device goes to the terminal (`[PUSH -> tok-1] Hi: There`); notification must have only title/body | ✅ |
| A12 | Client/staff separation on every new operation | ✅ |

## B. Manual / live

| # | Step | Result |
|---|---|---|
| B1 | `manage.py migrate` on the local app database applies the new choices and one-to-one constraints | ✅ |
| B2 | The reactivation task run on the imported data (rolled back): 0 applications reactivated, the same as the legacy baseline | ✅ |
| B3 | `sync_schedules` now schedules `reactivate_borrowers` at 22:05 UTC from configuration | ✅ |

## C. For your review

A28 in `autonomous-decisions.md` (photo placeholders no longer written on read, `fcmToken` now real, deviceInfo fixed, idempotent sign-up).
Still to build for these types: the loan-application relations on `BusinessObject` (slice 2d) and `loans` (2e).
