# UAT: New Django-owned models, SQL import, staff/client auth (D21 to D23)

Date run: 2026-11-21. Result: **all items passed.** This replaces the unmanaged-model approach of Phases 1 and 2a;
their UAT documents describe the earlier state.

## A. Automated

| # | Check | Result |
|---|---|---|
| A1 | Whole suite | ✅ 199 tests, 99.40% coverage (gate 95%) |
| A2 | Tests live with their app (`apps/<app>/tests/`, `config/tests/`, `contract_tests/tests/`); no top-level `tests/` | ✅ |
| A3 | Django reproduces Flask's recorded answers for `CurrentLender`, `GetRoles`, `GetAllUser` from the **imported** data | ✅ (documented differences: A26) |
| A4 | Schema guard: no type or operation beyond the contract; identical signatures | ✅ |
| A5 | Staff/client guards: client refused on staff operations, staff refused on client operations, permission checked with `user.has_perm`, non-staff lender refused | ✅ `apps/api/tests/test_guards.py` |
| A6 | Imported Flask-Bcrypt hashes verify (`bcrypt$…`); none left unusable | ✅ |

## B. Data import (`scripts/import_legacy.sh`, `db/import_legacy.sql`, run against the sanitized copy)

| # | Check | Result |
|---|---|---|
| B1 | Done entirely in PostgreSQL (`pg_dump` the old schemas next to the new tables, one transaction of `INSERT … SELECT`, drop the old schemas); no ORM, no Python importer | ✅ about 30 s for 17k borrowers, 118k business photos |
| B2 | 43 tables copied; row counts old vs new reported per table | ✅ every table equal except 5 `business_transactions` rows that had no business (orphans, reported, A26) |
| B3 | Primary keys preserved (GraphQL global ids stay valid); sequences continue after the largest id | ✅ |
| B4 | Money totals of loans, loan payments and collections equal old vs new (the script rolls back otherwise) | ✅ (but see B10) |
| B5 | Roles became Django groups with the same ids; permissions became Django permissions; the script fails if a legacy permission is missing from `apps/users/permissions.py` | ✅ 6 groups, de-duplicated membership |
| B6 | Current application stage and loan status are now columns, derived from the latest active history row | ✅ |
| B7 | Refuses to run twice into a non-empty target | ✅ |
| B8 | Source database only read; the real `umf` database was not touched (the copy `umf_contract` was used) | ✅ |
| B9 | Test database is a clone of a template built from the same migrations and SQL (`make test-db`) | ✅ |

| B10 | **Correction (found in slice 2d):** this section did not check timestamps, and they were shifted 3 hours by the server time zone. Fixed; the import now verifies times and rolls back on any difference | ⚠️ fixed, see A29 |

## C. Manual (browser, Playwright, local server on the imported sanitized data)

| # | Step | Result |
|---|---|---|
| C1 | Sign in to `/admin/` with a phone number and password | ✅ after fixing a bug found here: `Referrer-Policy: no-referrer` made the browser send `Origin: null`, so Django's CSRF check refused the form. Now `same-origin`, with a regression test |
| C2 | Loans changelist, filters, inlines (status history, penalties) | ✅ `uat-evidence/phase-2-rebuild-admin-loans.png` |
| C3 | Money tables (collections, disbursements, loan payments) are read-only in the admin | ✅ |
| C4 | Configurations admin (validation, audit, reset) | ✅ rebuilt after I deleted it by accident; its 4 tests pass again |

## D. Not done yet (next)

Forms, borrowers/businesses, applications/quotes, loans/penalties, payments/callbacks, reports and the Celery jobs on the
new models; the import has not been run against the real `umf` database (do that at cutover, on a fresh dump).
