# What runs today

Read-only AWS calls with the `umf` profile on 2026-12-01 (account `735055276513`), plus the repositories. Not a complete
audit: `me-south-1` timed out, and IAM, secrets and servers' contents were not looked at.

## Fixed on 2026-12-01

- **Anyone could upload to the dashboard buckets** (`umf-dashboard`, `www.umf-dashboard`, served on
  `dashboard.umfapp.com`). Outsiders had, from June 2023 to July 2026, including "Internal Authorized Security Audit"
  files that were **not UMF's**. Now: public read only, no anonymous upload, list or delete (tested), ACLs disabled.
  The site's own files dated from November 2022, so they had not been overwritten.
- **A copy of the production database was open to the internet** (`testdb-replica`). **Deleted.** Its logs for
  28 November to 1 December show password guessing from the internet, all rejected for not using TLS. Successful
  sign-ins were not logged and older logs are gone, **so earlier access cannot be ruled out**. It held the same data and
  accounts as `testdb`.

Evidence (outsiders' files, database logs, previous bucket settings) is in `../../reports/security-2026-12-01/`, outside git.

## Still to fix

1. **Firewall: fixed.** Security group `sg-01e6661b1da129bac` now allows only 8000 from the load balancer and 5432 from
   itself; SSH and everything else are closed to the internet (checked; the API stayed healthy). To log in to a server,
   add port 22 for your own address and remove it afterwards. Previous rules:
   `../../reports/security-2026-12-01/deleted/security-group-before.json`. Check that the nightly jobs ran.
2. **Passwords.** The database password has not changed since the exposure.
3. **Accounts.** IAM users with administrator rights, some without MFA, and long-lived keys: see [access.md](access.md).
4. **No audit trail** is configured (no CloudTrail trail), so only 90 days of management events exist and none of the
   S3 uploads. The 90 days show no new users or keys. Add a trail with the new platform.
5. The AWS Organization and single sign-on set up on 2026-12-01 are intended (confirmed).
6. **Customer photos are in the United States and readable by anyone with the link** (`umf-mobile`, `umf-mobile-prod`).
   Stored links contain phone numbers. Fixed by the migration.

Also fixed: real customer data had been committed in `umf-backend-app/contract/golden/`. It had **never been pushed**
(the GitHub repository was empty). History was rewritten with masked recordings, old objects deleted, then pushed.
The older repositories on GitHub were scanned: no data dumps or secret keys, only a few phone numbers in test and
source files, and expired signed upload links in an old `umf-backend` test file.

**Bahrain (`me-south-1`)** could not be checked: no endpoint accepts a connection. Press reports say AWS announced on
15 September 2026 that it cannot restore the region after war damage
([Help Net Security](https://www.helpnetsecurity.com/2026/09/17/aws-middle-east-outage-permanent-data-loss-bahrain-uae/),
[InfoQ](https://www.infoq.com/news/2026/09/aws-middle-east-data-loss/)); not confirmed from AWS's own dashboard. Billing
shows no servers, disks, addresses or stored data there, only a few hundred storage requests in November. So the four
buckets (`umf-backend-deployment`, `umf-dashboard-deployment`, `umf-eks-terraform-state`, `umf-legal`) are probably
unreachable and their contents lost. Old deployment bundles and state can hold passwords: rotate those regardless.

**The old production API serves `/stream` without sign-in.** It carries payment transaction IDs and status codes only, and
nothing reads it. Removed from the new app (D34); open on the old one until switch-over, or until blocked at its load
balancer.

Not looked at: other regions' audit events, servers' contents.

## Inventory

As found on 2026-12-01, before the fixes above. The cost figure includes the deleted replica.

| What | Today |
|---|---|
| API | Flask on one `t4g.medium` in an auto-scaling group (1 to 2) behind `umf-prod-lb`, London; deployed by CodeDeploy |
| Database | RDS PostgreSQL 18.3, `testdb` (`db.t3.micro`, 20 GB, single zone, 7 days' backups) **which appears to be production** |
| Cache | ElastiCache `umf-redis` (`cache.t3.micro`) |
| Jobs | `umf-backend-jobs-v1` (`t3.micro`), started and stopped on a schedule: about 21:50 to 22:20 and 07:20 to 07:45 UTC |
| Registry | ECR: `umf-backend-prod`, `umf-backend-jobs`, `umf-dbt` |
| Photos | `umf-mobile`, `umf-mobile-prod` (`us-east-2`) |
| DNS | Route 53 zone `umfapp.com`. `backend.` → London load balancer; apex and `www` → Firebase (**the live dashboard**); `dashboard.` → CloudFront → S3 `umf-dashboard` (a November 2022 build); `license.` → CloudFront → S3 (`us-east-1`) |
| Dashboard | `umf-dashboard` repository; `firebase-deploy.yml` deploys `master` to project `umf-loan-app-prod` (last on 2026-11-21) and `staging` to `umf-loan-app` (last in 2023) |
| Other buckets | deployment (`umf-prod-deployment`; two in `me-south-1`), Terraform state (several regions), `umf-apks`, legal and dashboard-test sites |
| Terraform | `umf-iac`: five repositories, partly consolidated in `umfapp-iac` |
| Cost | About **US$127 a month before tax** (November): RDS 36, EC2 36, networking 18, load balancer 19, Redis 14, rest 4 |

## Things that do not match

- `backend-test.umfapp.com` did not answer. The staging branch of the old pipeline has no AWS sign-in step (it is
  conditioned on `master`), so it may not deploy at all.
- The expiry job is scheduled at 22:20 UTC, when the jobs server is being stopped. It may never run today.
- The jobs server also starts around 07:20 UTC, with no job in its pipeline at that time. The pipeline edits the
  existing crontab, so read it once before deleting the server, in case a line was added by hand.
- The dashboard's `main.yml` (S3) writes only to test buckets, last written in January 2023. The dashboard repository's
  `staging` branch is behind `master` (last commit August 2025).
- The mobile app's production build has `https://backend.umfapp.com` built in. **So switching over means moving that name,
  with no app release.**
- Pipelines use stored AWS access keys in places (jobs, old backend env files).
