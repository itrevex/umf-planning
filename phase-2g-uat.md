# Phase 2g UAT: Reports, portfolio, targets, holidays, staff management, /stream, uploads, health

Date run: 2026-11-21. Result: **all items passed.** With this slice **every operation of the Flask GraphQL contract exists**:
all 54 mutations and every query, with identical signatures (a test now fails if any type, field or argument is missing,
added or different). MTN is not set up in production, so MTN collections are switched off (`MTN_ENABLED`, default off) and
a borrower with an MTN number is told to use Airtel.

## A. Automated

| # | Check | Result |
|---|---|---|
| A1 | Whole suite | ✅ 474 tests, 98.99% coverage (gate 95%) |
| A2 | **The whole contract is implemented** (types, fields, arguments, 54 mutations) | ✅ `test_the_whole_contract_is_implemented` |
| A3 | `GetReports` (weekly report with PAR and targets) equals Flask's recording on the same data | ✅ |
| A4 | Calendar rules: ISO week, month (leap years), a week across two months, working days with holidays | ✅ |
| A5 | Targets: a month's target as set, shorter periods by working days, two-month periods need both targets, holiday table honoured | ✅ hand-calculated |
| A6 | Report rows: branch is the application's, then the business's, then Sir Apollo; per-branch and total rows; target and rate; clientele; officer filter | ✅ |
| A7 | Portfolio at risk worked out as of the end of the period, ignoring later payments | ✅ |
| A8 | A branch officer is confined to their own branch whatever they ask for; reports, loan officers, targets, holidays need the dashboard permission; targets, holidays and monthly goals need the portfolio permission | ✅ |
| A9 | CSV export is the same report as the screen; 401, 403, 400 for bad parameters | ✅ |
| A10 | Staff management: create (password hashed and usable, roles replaced, unknown permissions refused), update, delete (not yourself, not unauthenticated), roles create, update, delete | ✅ |
| A11 | `node(id)`: staff only, each kind of object needs its own query's permission | ✅ |
| A12 | Uploads: signed S3 URLs, local development storage, file-type, photo-type and phone rules, borrowers only for themselves, path traversal refused, size limit | ✅ |
| A13 | `/stream`: events as server-sent events, keep-alives, a limit on open streams, optional token, clean-up when the browser leaves, events carry ids and status only | ✅ |
| A14 | `/healthcheck/details` for staff only; the public check says nothing more | ✅ |

## B. Manual / live (local server, sanitized data)

| # | Step | Result |
|---|---|---|
| B1 | Weekly report: 2026-10-26 to 2026-11-01, 3 branches, summary with portfolio outstanding and PAR | ✅ |
| B2 | CSV export for August 2026 downloads with the branch rows and targets | ✅ |
| B3 | Upload: signed URL, `PUT` a file, `GET` it back | ✅ |
| B4 | Health details with disk and load | ✅ |
| B5 | `/stream` open in a terminal, an event published from another process arrives within the second, without the message text | ✅ |
| B6 | `scripts/reset_and_import.sh`: refuses without `CONFIRM_PURGE`, refuses when old and new are the same, purges and re-imports in about a minute | ✅ |

## C. For your review (A33)

1. **`portfolio` returns this month's targets.** Flask returned whichever active row came first, which on the data is October 2022.
2. Three divisions that crashed in Flask are guarded (no acquisition target gives 0%).
3. `collectionTargetLastMonth` matched last month in *any* year in Flask; now last month of the right year.
4. `deleteLender` needed no sign-in in Flask. It now needs `create_lender`, and you cannot delete yourself.
5. `node(id)` was open to anyone in Flask; now staff only with the matching permission.
6. Officer-filtered reports use the explicit officer assignments (the first row of each stage, A29), not "latest row".
7. `/stream` holds a connection per viewer: run it under a server that handles many slow connections (gunicorn with threads
   or an ASGI server), not a single sync worker.
