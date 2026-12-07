# Target design

Region: London (`eu-west-2`). Copy `centenary/cente-leads-iac`: separate Terraform stacks with their own state, one config folder per environment,
pinned versions, GitHub sign-in by OIDC (no stored keys), secrets outside Terraform.

```
umf-app-iac/
  bootstrap/aws-state/          S3 and KMS for state, once
  stacks/platform/              network, keys, buckets, queue, registry, database, secrets, certificate, load balancer, cluster, CI roles
  stacks/backend/               web and worker services, their roles and logs, deploy role
  stacks/observability/         Prometheus, Loki, Grafana, exporters (replaces the old Grafana)
  modules/                      copied from centenary, then trimmed
  stacks/account/               what exists once: DNS zone, GitHub OIDC, audit trail, budgets
  stacks/foundation/            what outlives a staging environment (below)
  environments/{staging,prod}/{foundation,platform,backend}/{backend.hcl,terraform.tfvars}
  scripts/                      tf-stack.sh, ci-apply.sh, restart_backend.sh, run_backend_command.sh, backend_shell.sh,
                                env-up.sh, env-down.sh (staging)
```

Branches: `staging` deploys staging **when it is up**, `prod` deploys production. A required approval for `prod` needs a
paid GitHub plan (the organisation is on the free one); otherwise production is applied and deployed by hand. The existing `umfapp.com`
zone is imported into the `account` stack; environments only look it up and add their own records.

```
 mobile, dashboard, Airtel, Africa's Talking
        │ HTTPS
   WAF + load balancer ──► backend-web (Fargate, uvicorn)  ──► RDS PostgreSQL (private)
                              │  tasks                           ▲
                              ▼                                  │
                             SQS (+ dead letters) ──► backend-worker (Celery + the one beat)
   private subnets; S3 (photos, private) through a gateway endpoint; secrets from Secrets Manager
```

## Staging exists only when needed (D32)

Production is always on. Staging is created for testing, such as this migration, and destroyed afterwards.

| Stays (`foundation`) | Created and destroyed (`platform`, `backend`, `observability`) |
|---|---|
| Image registry, KMS key | Network, NAT, load balancer, WAF |
| Secrets, with their values and the `LIVE` label | ECS cluster and services, queues |
| Certificate and its validation record | RDS (no final snapshot, no deletion protection) |
| Photo bucket; bucket holding the masked database | `backend-test.umfapp.com` record; alarms and logs |
| Deploy roles | Grafana (dashboards are code, so they come back) |

- `env-up.sh staging`: apply, load the masked database, create users, migrate, `sync_schedules`, deploy, smoke test.
  `env-down.sh staging`: destroy, and check nothing billable is left. Both also as manually started workflows.
- Nothing in the staging database survives; test data is whatever was loaded.
- A push to `staging` while it is down only builds the image. **A deploy never creates the environment.**
- A daily check reports staging left running; destroying stays a deliberate action.
- While down, `backend-test.umfapp.com` does not resolve, so staging builds of the apps do not work.
- The outgoing address changes each time. If a provider's test service allow-lists it, keep a fixed address in
  `foundation` (about 4 a month).
- Production never has this: `env-down.sh` refuses it, and deletion protection stays on.

## Secrets

As `centenary`; **no `.env` files anywhere** (not on servers, not written by CI).

| Secret (`umf-<env>/...`) | Holds | Who sets it |
|---|---|---|
| `backend/runtime` | One JSON object: `JWT_SECRET`, `SECRET_KEY`, provider keys, callback secret, `SENTRY_DSN` | An operator; Terraform creates it empty |
| `database/application` | The restricted database user the app runs as | Terraform generates it |
| `database/monitoring` | Read-only user for Grafana's exporter | Terraform generates it |
| RDS master | Used only for migrations and creating the users above | RDS manages it |

- ECS passes `backend/runtime`, at the version labelled `LIVE`, to the container as `RUNTIME_CONFIG`
  (`config/env.py`: task environment, then runtime secret, then default). **Built in the app.**
- Changing a secret: edit it, then `scripts/restart_backend.sh`, which checks it, moves `LIVE` and restarts;
  `--rollback` returns to the previous one. The script and its checker are copied from `centenary` and given UMF's keys.
- Locally the app needs no secrets: defaults and `console` backends.
- CI uses OIDC; no AWS keys or app secrets stored in GitHub.

## Where UMF differs from `centenary`

| Topic | UMF |
|---|---|
| Web server | `uvicorn`, not `gunicorn`. Container stop timeout 100 s (server cuts at 90 s, so a payout request can finish) |
| Schedules | In the database. Beat runs in the single worker; each deploy runs `sync_schedules` |
| Redis | None (D25) |
| Photos | A private bucket replaces the documents bucket; no audit bucket until something writes to it |
| Wiki, dashboard forwarding secret, email service (SES) | Not copied |
| Dashboard | Stays on Firebase unless I8 says otherwise; not part of this Terraform |
| Database | PostgreSQL 18; TLS required |
| `/admin` | Blocked at the load balancer except listed addresses (this also covers its missing login limit, D27) |
| WAF | Test with real traffic: its default body-size and per-address rules can block large queries, provider callbacks, and many phones behind one mobile-network address |
| Observability | CloudWatch alarms and Sentry (EU) from the start, then the `observability` stack as `centenary`: Prometheus, Loki and Grafana on ECS |

Alarms from day one: API errors and no healthy task, **forms that fail to load** (the mobile app cannot show a page without them), database storage and CPU, messages in the dead-letter queue, and **a
daily job that did not finish** (a crashed run is not retried).

## Sizes and cost

Rough monthly estimates in US dollars, before tax, from list prices and `centenary`'s figures. Infracost priced the
staging `platform` stack on 2026-12-06 at **$82** (NAT 37, load balancer 19, database 16, WAF 10), in line with the table;
the `backend` stack (one web and one worker task, 0.25 vCPU, 1 GB, ARM) adds **$24**, so staging left on is about **$106**. They **exclude the observability stack**.
The staging column is what it would cost if left on all month.

| Item | Staging | Production |
|---|---|---|
| NAT gateway | 35 | 35 (one; one per zone adds about 35 each) |
| Load balancer | 20 | 20 |
| Fargate (ARM) | 15 (web and worker, 0.25 vCPU) | 45 (two web tasks of 0.5 vCPU, one worker) |
| RDS | 15 (`db.t4g.micro`, one zone) | 55 (`db.t4g.small`, two zones) |
| WAF, secrets, keys, logs, S3 | 10 | 20 to 30 |
| **Total** | **about 95** | **about 175 to 185** |

Staging up costs about **3 a day** (about 22 a week); down, about **2 to 5 a month** for what stays.

Today is about 127. Afterwards, with staging normally down, the total is **about 180 to 190**. While old and new run side
by side with staging up, about 400 a month.

To spend less: a production database in one zone saves about 28, at the price of downtime if that zone fails. Not
recommended for money.
