# Risks and Open Questions

## Risks

| # | Risk | Mitigation |
|---|---|---|
| R1 | Subtle output differences: enum casing, null vs `[]`, error shapes, date formats | Contract suite + SDL diff in CI (D5) |
| R2 | Several writers on one DB during transition: Flask, Django, the old jobs, and Celery | `managed=False` (D3); one writer per job (D13); no schema changes until cutover (D17) |
| R3 | Rewrite stalls at ~80% because of edge cases in loan, payment, and report logic | Port faithfully (D10); port by domain with a clear done criterion (D9) |
| R4 | Dual maintenance: Flask fixes must also land in Django | Keep the overlap short; track Flask commits after `3e3cc87` |
| R5 | graphene 2 → 3 behaviour changes | SDL diff; explicit enum and naming configuration |
| R6 | Existing JWTs rejected after cutover | Token-compat middleware tested with captured real tokens (D8); same `JWT_SECRET` at cutover |
| R7 | Little existing contract coverage (3 of 55 test files hit GraphQL) | Phase 0 builds it before any porting |
| R8 | **Security regression.** Django app ships weaker than hardened Flask (authz gaps, open callbacks, introspection on, no rate limits) | [security-baseline.md](security-baseline.md) as requirements; port the authz audit test and the UAT checklist |
| R9 | **Double-running or missed jobs** at cutover: penalties or SMS applied twice, or never | One writer per job; locks; idempotent tasks; "did not run" alert; keep old script for one release |
| R10 | Celery beat run as more than one instance double-fires every schedule | Exactly one beat deployment; document in the deploy config |
| R11 | Penalty rule change alters money owed by borrowers; wrong or retroactive application | D16: after parity, behind a flag, no retroactive posting, reconciliation diff, finance sign-off |
| R12 | Tests or tooling write to the local `umf` DB, which holds real-shaped data | Tests use a copy; settings guard against running tests on a DB not named as a test DB |
| R13 | Production DB user lacks permission to create the `django` schema | Check early (Q9); fall back to a separate database for Django-internal tables |
| R15 | An unknown consumer of the DB: ECR repo `umf-dbt` and a `dbt` schema suggest dbt runs against it | Identify what dbt reads or writes before cutover and before any schema ownership change |
| R16 | Prod values for config were set via GitHub secrets (interest rate, minimum amount, fixed fees) and cannot be read back; wrong seed means wrong loan quotes | Seed prod values (interest 0.105, fixed fees 6000, minimum 100000); compare quotes old vs new on sample loans |
| R14 | Mobile app cannot be updated quickly; any contract change strands old app versions | No client-visible breaking changes; S3 presigned-POST change tracked separately |
| R17 | SQS delivers a job twice: penalties or SMS applied twice | Advisory lock per job; tasks safe to repeat; run each job twice in staging |
| R21 | A worker dies midway through a daily job: the job is not retried and reminders for that day are missed | Rerun command built ([celery-jobs.md](celery-jobs.md)); alert when a job does not finish still needed |
| R18 | Rate limits, token checks and `/stream` polling add load to Postgres | Not measured. Load-test in staging and size the database in the redesign |
| R19 | SQS setup has only been tested as settings, never against a real queue; the container image has not been built since `pycurl` was added | Build the image in CI; run every job through a real staging queue |
| R20 | The old Flask app still needs its Redis until it is retired; `umf-iac` defines it as Redis 6.0, which may be near end of standard support | Check the AWS date and what production actually runs; remove it with Flask (Phase 4) |

## Open questions

Marked **blocking** if work cannot start without the answer.

- ~~**Q1:** repo name~~ `umf-backend-app` (D19).
- ~~**Q2:** GraphQL library~~ graphene-django 3 (D7, D19).
- [ ] **Q3:** Seed data for contract tests: copy of local `umf` data (sanitized) or hand-built fixtures? (Phase 0)
- [ ] **Q4:** Are enums stored by name or value in each table? Check against the local `umf` DB (Phase 1).
- [ ] **Q5:** Extract the full set of GraphQL operations from the dashboard and mobile code (about 73 files, about 100 operations).
- [ ] **Q6:** Hosting for web, Celery worker, and Celery beat: to be decided in the infrastructure redesign (D26). Known today: jobs run on EC2 `umf-backend-jobs-v1` (eu-west-2); the web app deploys from the `umf-backend` pipeline (ECR `umf-backend-prod`).
- [ ] **Q8:** Python and Django versions. Proposed: latest Python 3.x and the current Django LTS.
- [ ] **Q9:** (Deferred, production only.) Can the prod DB user `CREATE SCHEMA django`? If not, where do Django-internal tables go?
- [ ] **Q10:** Verify the live crontab on the jobs EC2 matches the workflow (schedules were taken from `umf-backend-jobs/.github/workflows/main.yml`, see [celery-jobs.md](celery-jobs.md)), and when the Quick Setup calendar stops the instance. Not blocking.
- [ ] **Q15:** Confirm the order of the standards work in [standards-alignment.md](standards-alignment.md).
- [ ] **Q12:** Penalty and cadence rules P2 to P9 in [penalty-and-cadence.md](penalty-and-cadence.md). Become configuration values; needed before the rule is switched on, not before it is built.
- [x] **Q13:** Production values supplied 2026-11-21: `LOAN_QUOTE_INTEREST_RATE=0.105`, `LOAN_QUOTE_MINIMUM_AMOUNT=100000`, `FIXED_FEES_AMOUNT=6000`. Seed these into the configurations app. Remaining: confirm there are no other production overrides (term days, growth, maximum, transaction fee rate), and note `local.env` values may differ from prod.
- [ ] **Q14:** Does the local `umf` DB work as-is for the Django app (unmanaged models, `inspectdb`)? If not, use the export and import fallback (D15). Answered in Phase 1.

Resolved:

- ~~**Q11:** Redis in production?~~ None for the new app (D25).
- ~~**Q7:** Should `umf-backend-jobs` move into Django?~~ Yes, as Celery tasks (D13).
