# Moving from IAM users to IAM Identity Center

Decided 2026-12-01 (D31): people sign in through IAM Identity Center; IAM users are removed. The organization is managed
from account `943297855425`; this account is `735055276513`. The `AdministratorAccess` and `SystemAdministrator`
permission sets exist here; `AdministratorAccess` was first used on 2026-12-01 at 12:53 UTC.

## What each IAM user does today

| User | Has | Used by | Remove |
|---|---|---|---|
| `isaac`, `Rogers` | Console password, **no MFA**, administrator | Sign-ins on 2026-12-01 and before | After each has signed in through Identity Center |
| `Victor` | Console (MFA), one active key, one inactive, a CodeCommit credential, administrator | Key made read-only calls, last 2026-09-29 | Ask Victor; then with the others |
| `terraform` | Console password (no MFA), administrator, two keys | `...MWJX` (2023): the `umf-backend-jobs` pipeline, **deactivated 2026-12-01**. `...MFM2` (2026): the `umf` CLI profile on a laptop | `...MFM2` once the CLI uses single sign-on |
| `s3-bucket` | One key from 2022, writes to `umf-mobile` | **The live app's photo uploads** (used 2026-12-01) | Only after switch-over. Removing it earlier breaks uploads |

Done 2026-12-01: `rds-auth` deleted (it had no password or keys); the jobs pipeline's key deactivated (the installed jobs keep
running; to deploy that repository again, reactivate it).

## Order

1. In Identity Center (management account): a user per person, **MFA required**, assign this account.
2. Each person signs in and checks they can do their work.
3. CLI: `aws configure sso` (profile `umf`), then deactivate `terraform`'s `...MFM2` key.
4. Deactivate (do not delete yet) console passwords and keys; wait two weeks.
5. Delete the users and the empty groups `api-access` and `umf-mobile-bucket-write`.
6. After switch-over: delete `s3-bucket` and `terraform`; remove AWS keys from GitHub secrets.

**2026-12-06:** `isaac`, `Rogers` and `Victor` deactivated, not deleted: inline deny-all policy `deactivated-2026-12-06`, Victor's two
keys and CodeCommit credential set to Inactive. They get new access through Identity Center. **Delete the three users after
2026-12-20**, once nobody needs them back. To undo: remove that inline policy and reactivate Victor's keys.

Root stays (it has MFA and no keys). Deactivating is reversible; deleting is not.

## CI roles

**Done 2026-12-01:**

- `github-deployer` could be assumed by any repository and branch under `umfadmin`, with full S3 access (including
  customer photos). Now: only `repo:umfadmin/umf-backend:ref:refs/heads/master`, the one pipeline that used it in the
  last 90 days, and only what that deploy needs (inline policy `umf-prod-deploy-only`). Checked with the policy
  simulator; the next real production deploy is the final proof.
- `github-iterex-deployer` trusted `repo:iterex/*`. **No GitHub account `iterex` exists**, so anyone registering the name
  could have used it (full S3, ECR, CodeDeploy). It had never been used. **Deleted.**
- No longer able to deploy: `umf-legal` (last wrote in January 2023) and the dashboard's old S3 workflow.

To undo: the previous settings are in `../../reports/security-2026-12-01/before/role-*.json`.

The new deploy roles are limited to `umf-app-iac` and `umf-backend-app`, their deploy branches, and what a deploy needs.
Delete `github-deployer` in stage 3.
The unused AWS and SSH secrets still stored in `umf-backend-jobs` go with that repository's archiving.
