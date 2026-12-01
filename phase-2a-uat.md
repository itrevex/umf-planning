# Phase 2a UAT: GraphQL Foundation and Authentication

Date run: 2026-11-21. Plan: [phase-2a-plan.md](phase-2a-plan.md). Result: **all items passed.** This slice is 4 of 43 queries and 7 of 54 mutations of the contract; the rest are slices 2b to 2g.

## A. Automated

| # | Check | Result | Evidence |
|---|---|---|---|
| A1 | Whole suite passes | ✅ 285 tests | `make test` |
| A2 | Coverage at least 95% | ✅ 99.6% | pytest coverage report |
| A3 | Django reproduces Flask's recorded answers for `CurrentLender`, `GetRoles`, `GetAllUser` (relay ids, cursors, connections, quirks) | ✅ identical after dropping tokens and timings | `tests/api/test_contract_users.py` |
| A4 | Same three queries compared **live**: running Flask (port 5001) vs running Django (port 8001) on the same sanitized data | ✅ all three IDENTICAL | live comparison |
| A5 | Schema guard: nothing in Django beyond the contract; every implemented type and operation has an identical signature; only the pending loan-application relations on `LenderObject` are missing | ✅ | `tests/api/test_schema_contract.py` |
| A6 | Efficiency: lenders list with roles and permissions costs a constant number of queries (not 2 per lender) | ✅ ≤ 8 queries | `test_lender_list_uses_constant_queries` |

## B. Tokens (compatibility with Flask-JWT-Extended, D8)

| # | Check | Result |
|---|---|---|
| B1 | Tokens minted by Flask-JWT-Extended (captured samples: borrower, lender with roles, lender without) decode with the shared secret | ✅ |
| B2 | Tokens issued here have exactly Flask's claim names (`fresh, iat, jti, type, sub, nbf, exp, phone_number, roles, permissions`) | ✅ |
| B3 | Lifetimes: lender 8 h, borrower 720 h | ✅ |
| B4 | Rejected: bad signature, expired, wrong type, garbage, revoked | ✅ |
| B5 | Token read from `Authorization: Bearer` or the `access_token_cookie`; malformed header rejected | ✅ |
| B6 | A bad token only fails operations that need auth; public operations still work (as in Flask) | ✅ |

## C. Endpoint security (security-baseline.md)

| # | Check | Result | Evidence |
|---|---|---|---|
| C1 | Introspection refused with 400 `Schema introspection is disabled` (switchable) | ✅ tests. Note: local settings enable it on purpose, so the live local server answers 200 | tests |
| C2 | Depth limit 15 and root-field limit 10, counted through fragments, with Flask's messages | ✅ | tests |
| C3 | Global per-IP limit and per-operation limits return 429 with `Retry-After` | ✅ | tests |
| C4 | Client IP taken from `X-Forwarded-For` per `TRUSTED_PROXY_COUNT`; forged entries ignored | ✅ | tests |
| C5 | Cross-site cookie-authenticated writes blocked with 403; bearer clients and same-site pass | ✅ also live (`403` from curl with a foreign `Origin`) | tests + curl |
| C6 | Resolver authorization with Flask's exact messages: "Authentication required", "Permission denied. User not found", "Permission denied. User does not have permission to view_lenders" | ✅ | tests |
| C7 | Password never returned (`******`), password hashes use bcrypt compatible with Flask-Bcrypt | ✅ | tests |
| C8 | Security headers on responses | ✅ live curl: `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer` | curl |

## D. Authentication flows

| # | Check | Result |
|---|---|---|
| D1 | `emailPasswordLogin` by email or phone; success, wrong password, unknown account all behave as Flask | ✅ |
| D2 | 5 failed logins lock the account for 15 minutes even for the right password; success resets the counter | ✅ also live: 5 "Wrong username or password", then "Too many attempts" |
| D3 | `updateLenderPassword`: wrong current password refused; success stores a bcrypt hash and clears `admin_password`; old password stops working | ✅ |
| D4 | Lender OTP: request sends the SMS **to the terminal** (`[SMS -> +256…] Your UMF Loan App code is …`); correct code returns a token; a used code cannot be reused | ✅ |
| D5 | OTP limits: 3 sends per phone per window; 5 wrong codes lock the phone and burn the code | ✅ |
| D6 | Play Store reviewer code `000000` works only when enabled and sends no SMS | ✅ |
| D7 | Borrower OTP: request creates or increments the `borrower_otps` row; verify marks it used; rate limit message as Flask | ✅ |
| D8 | `verifyBorrowerToken` returns the same token until half its life is gone, then a fresh one | ✅ |
| D9 | Africa's Talking live SMS backend: request shape, success statuses `10x`, failures reported not raised (live backends are unreachable locally) | ✅ unit-tested with a fake session; **not** exercised against the real provider |

## E. Faithful quirks kept (D10) and legacy bugs not copied

| # | Item | Decision |
|---|---|---|
| E1 | `phoneNumber` replaces every `256` with `0` | kept |
| E2 | `permissions` repeats a permission per role granting it | kept |
| E3 | Duplicate `lender_roles` rows (lender 3 has `admin` four times) count once | matches Flask |
| E4 | `emailPasswordLogin` token has no role claims | kept |
| E5 | `updateLenderPassword` for an unknown user returns `E1002: User not found` | kept (a first draft of mine returned a friendlier message; the contract test caught the difference) |
| E6 | Order of `permissions` is unspecified in Flask | deterministic by id; contract compares as unordered (A24) |
| E7 | Error object rewrites its own message after one custom raise | **not copied** (A21) |
| E8 | Token refresh dropped the `phone_number` claim | **not copied** (A23) |
| E9 | Throttle `INCR` on a pickled value (500 on Redis) | **not copied** (A13; native INCR/EXPIRE) |

## F. Manual (browser)

| # | Step | Result |
|---|---|---|
| F1 | GraphiQL opens at `/graphql` on the local server (DEBUG only) | ✅ `uat-evidence/phase-2a-graphiql.png` |
| F2 | `{ test }` returns `Hello World` | ✅ |
| F3 | Real lender data was **not** queried or screenshotted on the local `umf` server | ✅ |

## G. Findings for you

- **A21, A23, A24** are new legacy-behaviour decisions to review.
- The dashboard and mobile `backend.graphql` files are stale versions of the schema (Phase 0, B2).
