# What is in the account, and what happens to it

Taken 2026-12-01, read only, account `735055276513`, all enabled regions **except `me-south-1`** (unreachable, see [current-estate.md](current-estate.md)). Decision D33: Terraform in `umf-app-iac` manages everything that stays; what does not serve the app is
deleted.

**Rule:** import what stays; do **not** import what will be deleted (delete it from a reviewed list). New things are only
made by Terraform. Resources that old `umf-iac` states still track are removed from those states first.

## Stays: import into `umf-app-iac`

Stack `account` (never destroyed with an environment, `prevent_destroy`):

| What | Note |
|---|---|
| Route 53 zone `umfapp.com` and the records that stay | apex, `www`, `staging`, `privacy` (all Firebase), Google verification, certificate validation |
| GitHub OIDC provider | Deploy roles are new |
| New: CloudTrail trail, state bucket and key, budgets | Applied 2026-12-06. Also GuardDuty (London, `us-east-1`, `us-east-2`; the two US ones go in stage 3) |
| New: `foundation` staging (key, ECR, secrets, certificate, photo and seed buckets, deploy role) | Applied 2026-12-06 |

## Replaced: new one built, old one deleted after switch-over

| Old | New |
|---|---|
| VPC `10.0.0.0/16`, security groups, load balancer, 3 Elastic IPs | New VPC and load balancer |
| 2 EC2 instances, auto-scaling group, key pair `umf-prod`, AMI `Umf-jobs`, EBS snapshot | ECS Fargate |
| RDS `testdb` | New RDS, data imported |
| ElastiCache `umf-redis`, SNS `umf_prod_sns_topic` | Not needed / new alarms |
| ECR (3), CodeDeploy, deployment buckets | New registry and pipeline |
| Certificate `backend.umfapp.com` | New certificate |
| Photo buckets `umf-mobile`, `umf-mobile-prod` | Private bucket in London |
| Roles `ec2-codedeployer`, `github-deployer`; user `s3-bucket` and its policies | Task and deploy roles |
| Systems Manager start/stop schedules (2 StackSets, their 6 roles) | Gone with the jobs server |

## Not serving the app: delete

| What | Evidence | When |
|---|---|---|
| Unused security groups: `launch-wizard-1` to `5` and others in the default VPC (open to everyone, attached to nothing), `Server to RDS rules`, `access rds` | No network interface uses them | With the old VPC, or sooner |
| Role `rds-monitoring-role` | Last used June 2024 | With `testdb`, after checking enhanced monitoring is off |
| `dashboard.` and `umf-dashboard-test.` sites: 4 distributions, 4 buckets, records, certificates | Old copies; the live dashboard is on Firebase | Any time |
| Log group of the deleted replica | Copy saved in `reports/` | Now |
| Key pair `terraform-key` (`us-east-1`), bucket `elasticbeanstalk-...` | Nothing running | After a look |
| 3 manual RDS snapshots | Contain customer data | Keep one final snapshot with a keep-until date; delete the rest |
| Terraform state buckets (5) | Old states | Last |
| `me-south-1` buckets (4) | Region reported lost | Delete if it ever returns |
| IAM users | [access.md](access.md) | |

## Not in this repository

IAM Identity Center and the organization are managed from account `943297855425`; their roles here appear by
themselves. AWS service-linked roles stay.

## Done on 2026-12-01

Deleted: roles `thisISATest-role-wqckt0d4` and `terraform-account-role` (it had **administrator** rights); groups
`api-access` and `umf-mobile-bucket-write`; four unused policies; `license.umfapp.com` (two distributions, certificate,
buckets `umf-legal-site` and `www.umf-legal-site`); bucket `umf-apks`; DNS records `backend-test.` and
`www.backend-test.` (they pointed at an address in `me-south-1` that did not answer). Copies of the files and settings are
in `../../reports/security-2026-12-01/deleted/`.

Old `umf-iac` states may still list some of these; do not apply them.
