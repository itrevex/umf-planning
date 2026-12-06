# Apply runbook: state, account, staging foundation

You run these steps yourself, in order. Each step says what to type, **what you should see**, how to check it worked, and
when to **stop**. Nothing here touches the live app (`backend.umfapp.com` keeps being served by the old servers).

The expected numbers below come from a dry run against your real account on 2026-12-02 (read-only: nothing was created).
If a number differs, do not apply; read "If something differs" at the end and send me the output.

Repository: `/Users/Gowa/Code/bored/umf/umf-app-iac`. Terminal: every command is run from that folder unless it says `cd`.

---

## 0. Before you start

| # | Do | You should see |
|---|---|---|
| 0.1 | `aws sso login --profile umf-sso` (browser opens, approve) | "Successfully logged into Start URL" |
| 0.2 | `aws sts get-caller-identity --profile umf-sso` | Account `735055276513`, role `AWSReservedSSO_AdministratorAccess_...` |
| 0.3 | `terraform version` | `Terraform v1.15.7` |
| 0.4 | `git status` and `git log --oneline -1` | clean tree; latest commit "add state bootstrap, account stack and staging foundation" |

**Stop** if 0.2 shows any other account number: the code refuses other accounts anyway.

Rules for the whole runbook:

- Always run `plan` first and read it. Only `apply` the saved plan file (`apply tfplan`), never a bare `apply`.
- Never run `terraform destroy` on `account` or `foundation`. Deleting by hand in the console is also off limits: Terraform now owns these.
- If the browser sign-in expires partway (error "token has expired"), run 0.1 again and repeat the failed command.

---

## 1. State buckets (once)

These hold Terraform's memory of everything else. Local state: **the file `bootstrap/aws-state/terraform.tfstate` is the only
copy.** Keep it (it is not in git).

```
cd bootstrap/aws-state
export AWS_PROFILE=umf-sso
terraform init
terraform plan -out=tfplan
```

**Expect:** `Plan: 18 to add, 0 to change, 0 to destroy.` Two deprecation warnings about `prefix` from the S3 module are harmless.

What the 18 are, for `shared` and `staging` each: one KMS key + alias, and one S3 bucket with versioning, encryption, public
access block, TLS-only policy, ownership controls and lifecycle.

**Stop** if anything is "to change" or "to destroy".

```
terraform apply tfplan
```

**Expect:** `Apply complete! Resources: 18 added, 0 changed, 0 destroyed.` and outputs `state_bucket_names` and `state_kms_key_arns`.

**Check:**

```
aws s3 ls --profile umf-sso | grep tfstate
```

shows `umf-shared-tfstate-735055276513-eu-west-2` and `umf-staging-tfstate-735055276513-eu-west-2`.

```
aws s3api get-public-access-block --bucket umf-shared-tfstate-735055276513-eu-west-2 --profile umf-sso
```

shows all four settings `true`.

**Back up the state file** (a copy somewhere safe, for example a password manager attachment or a private drive):
`bootstrap/aws-state/terraform.tfstate`. Then `cd ../..` back to the repository root.

Cost: about $2 a month (two KMS keys).

---

## 2. `account` stack (DNS, budget, GitHub trust, audit trail, GuardDuty)

This stack **imports** things that already exist (DNS zone, five DNS records, the GitHub trust provider, the budget) and
adds the security services.

```
./scripts/tf-stack.sh account shared init
./scripts/tf-stack.sh account shared plan -out=tfplan
```

**Expect exactly:** `Plan: 8 to import, 48 to add, 3 to change, 0 to destroy.`

How to read it. Scroll up and check each group:

**8 to import** (existing things Terraform adopts, shown as "will be imported"/"imported from"):

| Resource | Imported from |
|---|---|
| `aws_route53_zone.this` | `Z0406340VGAB5S7AG81S` (umfapp.com) |
| `aws_route53_record.domain` x5 | apex A, apex TXT, `www`, `staging`, `privacy` |
| `aws_iam_openid_connect_provider.github` | `token.actions.githubusercontent.com` |
| `aws_budgets_budget.monthly` | `My Monthly Cost Budget` |

**3 to change.** These must be **tags only**. Each of the three (the zone, the OIDC provider, the budget) should show:

```
+ "Environment" = "shared"
+ "ManagedBy"   = "terraform"
+ "Project"     = "umf"
```

and, on the zone and the OIDC provider only, `- "created" = "manually" -> null` (the old hand-made marker tag is dropped).
Nothing else may change. In particular:

- the budget stays `limit_amount = "180.0"`, USD, monthly, with its three notifications;
- the OIDC provider keeps `thumbprint_list = ["1c58a3a8518e8759bf075b76b750d4f2df264fcd"]` and `client_id_list = ["sts.amazonaws.com"]`;
- no DNS record shows any change (they are only imported). The zone also shows `+ force_destroy = false`, which is a default, harmless.

**48 to add:** the audit trail (CloudTrail, its KMS key and an encrypted private log bucket, about 10 resources); GuardDuty
in three regions (London, N. Virginia, Ohio), each with a detector, 6 protection features, an SNS topic, an email
subscription and an alert rule (about 12 each); IAM Access Analyzer; default EBS encryption in London.

**Stop** (do not apply, send me the output) if you see any of: `destroy`, `must be replaced`, a DNS record "to change",
a different budget amount, a different thumbprint, or counts that differ from the line above.

```
./scripts/tf-stack.sh account shared apply tfplan
```

**Expect:** `Apply complete! Resources: 8 imported, 48 added, 3 changed, 0 destroyed.` (GuardDuty and CloudTrail take a minute or two.)

### 2.1 Confirm the alert emails (you must do this)

Three emails from "AWS Notifications" ("AWS Notification - Subscription Confirmation", one per region) go to
`umfapp256@gmail.com`. Open each and click **Confirm subscription**. Until you do, security alerts are not delivered.

### 2.2 Checks after applying

| # | Command | You should see |
|---|---|---|
| 2.2.1 | `dig +short NS umfapp.com` | the same four `ns-...awsdns` names as before (unchanged) |
| 2.2.2 | `curl -s -o /dev/null -w "%{http_code}\n" https://backend.umfapp.com/healthcheck` | `200` (the live app, untouched) |
| 2.2.3 | `curl -s -o /dev/null -w "%{http_code}\n" https://www.umfapp.com` and `https://privacy.umfapp.com` | `200` each |
| 2.2.4 | `aws cloudtrail get-trail-status --name <trail name from the apply output> --profile umf-sso` | `"IsLogging": true` |
| 2.2.5 | `aws guardduty list-detectors --region eu-west-2 --profile umf-sso` (also `us-east-1`, `us-east-2`) | one detector id in each |
| 2.2.6 | `aws iam list-open-id-connect-providers --profile umf-sso` | the GitHub provider still listed (the old `github-deployer` role depends on it) |
| 2.2.7 | `./scripts/tf-stack.sh account shared plan` | `No changes. Your infrastructure matches the configuration.` |

Optional alert test (after confirming the emails), in London:

```
DET=$(aws guardduty list-detectors --region eu-west-2 --profile umf-sso --query 'DetectorIds[0]' --output text)
aws guardduty create-sample-findings --detector-id $DET --finding-types Recon:EC2/PortProbeUnprotectedPort --region eu-west-2 --profile umf-sso
```

You should get a GuardDuty email within about 5 to 10 minutes (sample findings are clearly marked as samples).

Cost: roughly $4 a month plus usage-based GuardDuty and CloudTrail data events.

---

## 3. `foundation` stack, staging

What staging keeps even when the rest of staging is switched off: encryption key, image registry, secret containers,
the certificate, the photo bucket, the bucket for the masked database copy, and the role that publishes images.

```
./scripts/tf-stack.sh foundation staging init
./scripts/tf-stack.sh foundation staging plan -out=tfplan
```

**Expect exactly:** `Plan: 32 to add, 0 to change, 0 to destroy.`

| Group | Resources |
|---|---|
| Encryption | application KMS key and alias `umf-staging-application` |
| Registry | ECR repository `umf-staging-backend` (immutable tags, scan on push), its policy and lifecycle |
| Secrets | `umf-staging/backend/runtime` (empty), `database/application` and `database/monitoring` with generated passwords |
| Certificate | for `backend-test.umfapp.com`, its DNS validation record and the validation wait |
| Photos | bucket `umf-staging-photos-735055276513-eu-west-2`: private, versioned, encrypted, TLS only, upload CORS for `https://umf-loan-app.web.app` |
| Masked database copy | seed bucket, private and encrypted |
| Deploy role | `umf-staging-backend-deploy` and its policy (image push only) |

**Stop** if anything is "to change" or "to destroy", or any bucket shows a public setting.

```
./scripts/tf-stack.sh foundation staging apply tfplan
```

The certificate step waits for DNS validation, usually 1 to 5 minutes. **Expect** `Apply complete! Resources: 32 added, 0 changed, 0 destroyed.`

### 3.1 Checks

| # | Command | You should see |
|---|---|---|
| 3.1.1 | `aws acm list-certificates --region eu-west-2 --profile umf-sso --query "CertificateSummaryList[?DomainName=='backend-test.umfapp.com'].Status"` | `["ISSUED"]` |
| 3.1.2 | `aws ecr describe-repositories --repository-names umf-staging-backend --region eu-west-2 --profile umf-sso` | `imageTagMutability: IMMUTABLE`, `scanOnPush: true` |
| 3.1.3 | `aws s3api get-public-access-block --bucket umf-staging-photos-735055276513-eu-west-2 --profile umf-sso` | all four `true` |
| 3.1.4 | `aws secretsmanager list-secrets --region eu-west-2 --profile umf-sso --query "SecretList[?starts_with(Name,'umf-staging')].Name"` | three names: `umf-staging/backend/runtime`, `.../database/application`, `.../database/monitoring` |
| 3.1.5 | `aws iam get-role --role-name umf-staging-backend-deploy --profile umf-sso --query Role.AssumeRolePolicyDocument` | trust names `repo:umfadmin@108054459/umf-backend-app@1478993006:ref:refs/heads/staging` (one repository, one branch) |
| 3.1.6 | `./scripts/tf-stack.sh foundation staging plan` | `No changes.` |

Cost: about $4 a month (keys, secrets, storage).

---

## 3A. Staging platform (network, database, load balancer) - when you want staging up

Not part of the first apply. Costs **about $3 a day** while it exists (Infracost: $82 a month if left on). Needs sections 1 to 3 done.

**First, one small change to foundation.** The database's logs are encrypted with the foundation key, and the key's policy
must allow CloudWatch Logs. `env-up.sh` refuses to run until this is applied.

```
./scripts/tf-stack.sh foundation staging plan -out=tfplan
```

**Expect:** `Plan: 0 to add, 1 to change, 0 to destroy.` The one change is `module.application_key.aws_kms_key.this[0]`, and its
policy gains one statement, `AllowCloudWatchLogs`, for `logs.eu-west-2.amazonaws.com`. **Stop** if anything else changes.

```
./scripts/tf-stack.sh foundation staging apply tfplan
```

**Then bring the platform up:**

```
./scripts/env-up.sh staging
```

It prints the plan and waits for `yes`. **Expect:** `Plan: 58 to add, 0 to change, 0 to destroy.` (VPC and subnets, one NAT
gateway, the S3 endpoint, security groups, the PostgreSQL 18 instance `umf-staging` with its parameter group and two log
groups, the task queue and its dead-letter queue, the load balancer with two listeners, two admin/metrics block rules, its
log bucket, the WAF and its association, the `backend-test.umfapp.com` record, the ECS cluster). The database takes about
10 minutes. **Stop** on any `destroy`, `must be replaced`, or a different count.

After it applies: `curl -s -o /dev/null -w "%{http_code}\n" https://backend-test.umfapp.com/healthz` returns `503` (the
load balancer is up and has no web tasks yet). That is expected until the backend stack is applied.

**Then the services.** `env-up.sh` now applies the `backend` stack after `platform`. Before it starts it checks, and
refuses with instructions if not:

1. Foundation has no pending change.
2. There is an image in the registry (`umf-staging-backend`): the first push from `umf-backend-app`'s pipeline on the
   `staging` branch, built for **ARM64**. Or name one with `--image-tag`.
3. The runtime secret `umf-staging/backend/runtime` has a version labelled `LIVE`. It is made empty by foundation and survives
   `env-down.sh`, so this is **once per environment**: `./scripts/init-runtime-secret.sh staging` (add `--dry-run` to see
   what it would write). It generates new random secrets, uses dummy provider values and a placeholder Firebase credential
   (or `--firebase-file` a test project's), saves them as a version and labels it `LIVE`. It never overwrites and never
   prints a value. Staging never sends SMS or moves money (`console`).

The first run also shows a small platform change: new **outputs** only (`cluster_arn`, `queue_name`), no resources. The
backend plan is about 21 resources (log groups, five roles, three task definitions, two services, autoscaling, three SSM
parameters, the pipeline's deploy policy); I could not plan it exactly before the platform outputs exist, so read it and
**stop** on any `destroy` or `must be replaced`. Once it applies, `/healthz` returns `200`. Anything that uses the database
fails until the users, schema and masked data are loaded (not scripted yet); the web task's health check does not use it.

**Take it down:**

```
./scripts/env-down.sh staging
```

Type `destroy staging`. It destroys the platform (the database goes with no final snapshot), then lists anything billable
still present. `./scripts/env-down.sh staging --check` runs only that check and changes nothing. Foundation stays.

---

## 4. When you finish

Tell me "applied" with anything that looked different. Then I will (1) update `planning/infra/inventory.md` and the stage-1
checklist, and (2) build the next slice: the staging network, database, load balancer and the `env-up.sh` / `env-down.sh`
scripts. Staging is switched on only when needed.

Also still open and yours to do (see `planning/infra/access.md`): turn on MFA for the people who still have IAM users, add
people to IAM Identity Center, and decide when the database password is changed.

---

## If something differs

| Symptom | What to do |
|---|---|
| `Error: Backend initialization required` | run the `init` command for that stack again |
| `token has expired` / `SSO session associated with this profile has expired` | `aws sso login --profile umf-sso`, repeat the command |
| `Error acquiring the state lock` | a previous run was interrupted; tell me, do not force-unlock yet |
| `AccessDenied` creating something | confirm 0.2 shows AdministratorAccess; send me the full error |
| Plan counts differ from this document | **do not apply**; send me the plan summary (the lines starting `#`) |
| An apply fails partway | do not re-run blindly; send me the error. Terraform keeps what it created and can continue safely, but I want to look first |
| `Error: ... already exists` on a create | something with that name exists outside Terraform; send me the name |
