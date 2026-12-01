# Phase 2b UAT: Forms and validations

Date run: 2026-11-21. Result: **all items passed.** Built on the new models (D21 to D23).

## A. Automated

| # | Check | Result |
|---|---|---|
| A1 | Whole suite | ✅ 219 tests, 99.27% coverage (gate 95%) |
| A2 | `getForm`, `LoanApplicationForms`, `Validations` match Flask's recorded answers, from the imported data | ✅ (forms on the same page compared unordered: Flask's order among ties was arbitrary) |
| A3 | Schema guard: forms types, 8 queries and 6 mutations match the contract exactly | ✅ |
| A4 | A form with all its fields, options, rules, actions and dependencies costs a fixed number of queries (not per field) | ✅ ≤ 9 |
| A5 | Access: login form public; other `user_*` forms need a token; non-`user` forms refused (E1006); `borrowerForms` and `loanApplicationForms` public; field and validation queries need a token | ✅ |
| A6 | Create a form with nested fields, options, actions, dependency and 3 kinds of rule; creating it again updates (no duplicates) | ✅ |
| A7 | Update, delete (fields go with it), unknown id → "object not found", id of another type → "Invalid id" | ✅ |
| A8 | Rule creation: constant with default or custom value/message, custom rule, E1005 when neither, unknown constant | ✅ |
| A9 | Permissions: create needs `create_form`; edit/delete need `modify_forms`; borrowers refused; anonymous refused | ✅ |

## B. Manual (local server on the imported sanitized data)

| # | Step | Result |
|---|---|---|
| B1 | With a client token: `form(titleKey: "user_national_id_form")` returns its 4 fields with rules; `loanApplicationForms` returns 17 forms | ✅ |
| B2 | `deleteForm` with no token | ✅ "Authentication required" (Flask allowed it) |
| B3 | Forms and fields in the Django admin (inline fields, options, rules) | ✅ covered by the admin tests; changelists load |

## C. For your review

A27 in `autonomous-decisions.md`: the permission rules you confirmed, the two Flask bugs not copied, and the cutover task
"check which production roles hold `modify_forms` / `create_form`".
