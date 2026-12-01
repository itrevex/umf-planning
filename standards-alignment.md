# Aligning with the `centenary` standard (D26)

Reference: `../../centenary/cente-leads-backend` and `cente-leads-iac`. Compared 2026-12-01. The comparison covers settings,
tooling, tasks and the infrastructure README; the application code of the two projects was not compared in depth.

## Already aligned

- `uv` with a locked environment; settings split by environment; apps under `apps/`; tests beside the code.
- `ruff` lint and format; `pre-commit`; 95% coverage gate.
- Celery on SQS with one predefined queue, long polling, 900 s visibility timeout; tasks run in-process locally and in tests (D25).
- One-time codes stored hashed in a table (D25).

## Gaps

| Area | `centenary` | UMF today | Proposed order |
|---|---|---|---|
| Configuration | Task environment, then runtime secret (`RUNTIME_CONFIG`), then `.env`, via `python-decouple` | Environment variables only (`config/env.py`) | 1 |
| CI and deploy | GitHub Actions: lint, tests, deploy to ECS with OIDC | No workflows in `umf-backend-app` | 1 |
| Infrastructure | Terraform stacks; ECS Fargate, SQS with dead-letter queue, RDS, secrets | `umf-iac`, to be redesigned | 2 |
| Environments | `dev`, `staging`, `prod` settings | `local`, `prod` | 2 |
| Database TLS | `DB_SSLMODE` | No setting | 2 |
| Logs, metrics, health | JSON logs, Prometheus metrics, `/healthz` and `/readyz` | Plain logs, no metrics, `/healthcheck` and `/_status/healthz` | 3 |
| Type checking | `mypy` with Django stubs | None | 4 |
| Line length | 100 | 120 | 4 (one formatting commit) |
| Hooks | Full tests on every commit | Full tests on every commit and push | Done 2026-12-01 |
| Django | 6.x | 5.2 | Decide |

Order: configuration and CI come first because the infrastructure redesign depends on both.

## Kept different on purpose

- **GraphQL** (not REST): the mobile app and dashboard depend on it (D2).
- **`uvicorn`** (not `gunicorn` with threads): `/stream` holds connections open.
- **Tests on Postgres** (not SQLite): rate limits and job locks use Postgres features (D25).
- **Schedules in the database** (`django-celery-beat`), so UMF can change run times (D18).

## Open

- Confirm the order above, and the remaining "Decide" row (Django 6).
