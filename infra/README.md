# Infrastructure migration

Move UMF to new infrastructure built the way `centenary/cente-leads-iac` is built, in Europe: staging first, then
production, then switch over, then remove the old estate.

Status: **2026-12-01: choices made (D28, D29); step 0 mostly done; application changes for staging largely built.** No new infrastructure created yet.

| Document | What it covers |
|---|---|
| [current-estate.md](current-estate.md) | What runs today, from a read-only look at AWS, and the problems found |
| [target.md](target.md) | The new design, what it copies from `centenary`, and the cost |
| [stage-1-staging.md](stage-1-staging.md) | Application changes, Terraform, and getting staging working |
| [stage-2-production.md](stage-2-production.md) | Building production, moving data and photos, switching over |
| [stage-3-retire.md](stage-3-retire.md) | Removing the old infrastructure and apps |
| [access.md](access.md) | Replacing IAM users with IAM Identity Center |
| [inventory.md](inventory.md) | Everything in the account: import, replace or delete |

## Order

| Step | Done when |
|---|---|
| 0. Close the open buckets and the public database (does not wait for anything) | Nobody outside can upload to the dashboard buckets or reach the replica |
| 1. Decisions below | Answered |
| 2. Application ready to deploy | CI green; image runs with deployed settings |
| 3. Staging | Dashboard and mobile work against it; every job and callback proven |
| 4. Production built, rehearsed | Import rehearsed and timed; rollback tried |
| 5. Switch over | `backend.umfapp.com` serves the new app |
| 6. Retire the old | Old resources gone; final snapshot kept |

## Decided (2026-12-01)

| # | Question | Decision |
|---|---|---|
| I1 | Region | **London** (`eu-west-2`). In Europe, not in the EU |
| I2 | AWS account | The same one (`735055276513`), names prefixed `umf-staging-` and `umf-prod-` |
| I3 | Terraform | A new repository, `umf-app-iac` |
| I4 | Staging hostname | `backend-test.umfapp.com` |
| I5 | Staging data | A masked copy (`scripts/sanitize.sql`, now covering mobile money numbers and the rest). Never raw production data |
| I6 | Photos | Private bucket; the API returns links that expire. Built |
| I7 | dbt | Not used. The `dbt` schema is not migrated; its image and repository are retired in stage 3 |
| I8 | Dashboard hosting | Stays on Firebase |
| I9 | Jobs server | Goes away. Its pipeline installs six jobs (22:00 to 22:20 UTC); the new app schedules the same six |
| I10 | `testdb-replica` | Was used by Grafana, which nobody uses. **Deleted.** Grafana is rebuilt as in `centenary` |
| I11 | Settings and passwords | No `.env` files. AWS Secrets Manager, read at runtime, as `centenary` ([target.md](target.md#secrets)) |
| I12 | Staging | Created only when needed, destroyed otherwise |

## Open

| # | Question |
|---|---|
| O2 | Change the database password and other secrets now, or only with the new system? |
| O5 | Keep a copy of production backups and photos in a second European region? The loss of Bahrain shows a whole region can go |
| O3 | Were the sign-ins by `isaac` and `Rogers` listed on 2026-12-01 expected? |
