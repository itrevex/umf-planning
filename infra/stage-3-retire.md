# Stage 3: retire the old

Start after production has run cleanly for an agreed period (suggest 30 days, including a month end).

Rule for every item: confirm nothing uses it (metrics, logs, DNS), take a copy if it holds data, remove, check the bill.

| Order | Remove | First |
|---|---|---|
| 1 | Old pipelines (`umf-backend`, `umf-backend-jobs`, old dashboard deploys), CodeDeploy | Disable, do not delete, for the rollback period |
| 2 | API auto-scaling group, jobs server and its start/stop schedules, old load balancer and certificate | |
| 3 | ElastiCache `umf-redis` | No connections |
| 4 | `testdb` (the replica is already deleted) | Final encrypted snapshot with a stated keep-until date (the unused `dbt` schema stays in it) |
| 5 | `umf-mobile`, `umf-mobile-prod` (US) | All links rewritten, files compared, no requests in access logs |
| 6 | ECR `umf-backend-prod`, `umf-backend-jobs`, `umf-dbt` (dbt is not used) | |
| 7 | Deployment buckets, `me-south-1` and `us-east-1` leftovers, old network and peering | `me-south-1` is reported lost: nothing to remove there |
| 8 | Stored AWS keys, `github-deployer`, SSH key pairs; **change every secret** that lived in old env files or CI | |
| 9 | Old Terraform state buckets and the local state files in `umf-iac` | Nothing left in them |
| 10 | Archive `umf-backend`, `umf-backend-jobs`, `umf-dbt`, the `umf-iac` and `umfapp-iac` repositories | Tag the last deployed commits |
| 11 | Old S3 dashboard: the `dashboard.` and `umf-dashboard-test.` distributions, records and buckets; the dashboard's `main.yml` | Can be done at any time. Redirect `dashboard.umfapp.com` to `www.umfapp.com` if people still use it |
| 12 | Application: drop the import tooling and the old-behaviour contract recordings | |
| 13 | GuardDuty in `us-east-1` and `us-east-2`: delete `module.threat_detection_us_east_1` and `_us_east_2`, and the `aws.us_east_1` / `aws.us_east_2` provider aliases, in `umf-app-iac/stacks/account` (`main.tf`, `versions.tf`, `outputs.tf`) | Only after items 5 and 7 are done, so nothing is left in those regions. Plan will show the destroys; London stays. Update the runbook's regions list (section 2 and check 2.2.5) |

Keep: the `umfapp.com` zone and the websites on Firebase (`www`, `staging`, `privacy`).
