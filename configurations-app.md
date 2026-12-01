# Configurations App

Decision: D18 in [decisions.md](decisions.md). Values that UMF decides (pricing, sizing, penalties, collection reminders, job schedules) are stored **in the database with code defaults**, editable in Django admin. They are not environment variables.

## Why

Today these values are scattered:

- Flask `src/settings.py` reads them from env vars (some overridden by GitHub secrets in the pipeline).
- `umf-backend-jobs` reads others from its own env (`PENALTY_RATE`, `TOTAL_COOL_OFF_DAYS`, ...).
- Some are hardcoded in the code (the 90-day penalty cap, round-up-to-100, the collection reminder day list).

Changing any of them needs a developer and a redeploy, and the same name can mean different things in two repos. One app, one place, one audit trail.

## What goes where

| Kind | Lives in | Examples |
|---|---|---|
| **UMF business values** | Database (this app) | Loan interest rate, min and max loan, penalty rate, reminder days, job run times |
| **Secrets** | Environment only | `JWT_SECRET`, API keys, DB password, Firebase key, `CALLBACK_SHARED_SECRET` |
| **Infrastructure** | Environment only | `DB_*`, `CELERY_*` (SQS), S3 bucket, provider base URLs, `SENTRY_DSN` |
| **Security switches and limits** | Environment only (D14) | `ALLOW_INTROSPECTION`, `GRAPHQL_MAX_DEPTH`, OTP limits, token lifetimes, `TRUSTED_PROXY_COUNT`, `PLAY_STORE_TEST_LOGIN_ENABLED`, `DISBURSEMENT_DRY_RUN` |

Security switches stay in env on purpose: the baseline requires startup checks, and an admin-editable "turn off introspection" or "skip callback verification" is a bigger risk than a redeploy. Easy to move later if wanted.

## Inventory of values to move

Defaults are what the code uses today. **Production may differ**: the pipeline overrides `LOAN_QUOTE_INTEREST_RATE`, `LOAN_QUOTE_MINIMUM_AMOUNT`, and `FIXED_FEES_AMOUNT` from GitHub secrets, and the secret values cannot be read back. UMF supplied the production values on 2026-11-21 (interest `0.105`, minimum `100000`, fixed fees `6000`). **Seed these, not the code defaults**: using the defaults would quote 10% interest and 5,000 fees instead of 10.5% and 6,000. Any other pipeline override is still unknown (Q13). Note `umf-backend/local.env` has `LOAN_QUOTE_INTEREST_RATE=0.20` and no fixed-fees override, so local Flask quotes differ from production. For contract tests, set the Flask side and the Django configuration to the **same** values explicitly. Production sets these three; the other pricing and sizing values use the code defaults unless found otherwise.

| Group | Key (proposed) | Today | Source |
|---|---|---|---|
| Loan pricing | `pricing.interest_rate` | code default `0.10`, **production `0.105`** | `LOAN_QUOTE_INTEREST_RATE` |
| | `pricing.transaction_fees_rate` | `0.00` | `LOAN_QUOTE_TRANSACTION_FEES_RATE` |
| | `pricing.fixed_fees_amount` | code default `5000`, **production `6000`** | `FIXED_FEES_AMOUNT` |
| | `pricing.term_days` | `60` | `LOAN_TERM_DAYS` |
| Loan sizing | `sizing.minimum_amount` | `100000` (production the same) | `LOAN_QUOTE_MINIMUM_AMOUNT` |
| | `sizing.maximum_amount` | `3000000` | `LOAN_QUOTE_MAXIMUM_AMOUNT` |
| | `sizing.growth_percentage` | `0.10` | `LOAN_GROWTH_PERCENTAGE` |
| | `sizing.quote_age_days` | `30` | `LOAN_QUOTE_AGE_DAYS` |
| Penalty | `penalty.rate_per_day` | `0.0015` | jobs `PENALTY_RATE` (confirmed by the approved quotation: 0.15%/day) |
| | `penalty.base` | `total_principal` (old) / `principal_in_arrears` (new) | hardcoded in `late_payment_penalty.py` |
| | `penalty.max_days` | `90` (old) / none (new) | hardcoded |
| | `penalty.rounding_step` | `100` (old) | hardcoded (`ceil(x/100)*100`) |
| | `penalty.grace_days` | `0` | new |
| | `penalty.effective_from` | unset | new (D16) |
| Cadence | `cadence.default` | `daily-term` (old) / `weekly` (new) | new |
| | `cadence.weeks_per_month` | `4` | new (monthly = 4 weeks) |
| Jobs | `jobs.<name>.enabled`, `jobs.<name>.run_at_utc` | see [celery-jobs.md](celery-jobs.md) | EC2 crontab |
| | `jobs.reactivation.cool_off_days` | `30` | jobs `TOTAL_COOL_OFF_DAYS` |
| | `jobs.expiry.application_days` | `7` | `LOAN_APPLICATION_EXPIRY_DAYS` |
| Collection alerts | `collections.reminder_days_before_due` | `[3, 0]` plus `[7, 14, 21]` if nothing collected | hardcoded in `collections_alert.py` |
| | `collections.overdue_alert_days` | `[1, 3, 7, 14, 21, 30, 40, 43, 45, 65, 80, 90]` | hardcoded in `collections_alert.py` |
| | `collections.sms_templates` | text in code | hardcoded (consider moving) |
| Communications | `comms.help_line` | `+256200915988` | `HELP_LINE` |
| | `comms.currency` | `UGX` | `CURRENCY` |
| | `comms.sms_sender_id` | `UMF-LTD` | `AFRICA_IS_TALKING_SENDER_ID` |

Check the collection day lists against the code during porting: the lists above were read from `get_message` and must be confirmed line by line.

## Design

**Registry in code, values in DB.**

- `apps/configurations/registry.py` declares every key once: name, type (decimal, int, bool, list of int, time, text), default, validation (min/max), group, and help text. This is the single list of what is configurable.
- A `ConfigValue` row stores an override: `key` (unique), `value` (JSON), `updated_at`, `updated_by`. **No row means the registry default applies.** A fresh or empty database therefore works with no seeding, and tests are simple.
- A `ConfigChange` table records every change (key, old, new, who, when). These values drive money, so changes must be auditable.
- Optional `effective_from` on a value, for changes that must start on a date (the penalty rule, P8), so a historical date can still be calculated with the value that applied then.

**One access path.**

```python
from apps.configurations import config

config.get("pricing.interest_rate")   # returns a Decimal, validated, default if unset
```

- Services and tasks read config through `config.get`; nothing else reads `os.environ` for these values. Values are cached briefly and invalidated on save, so a hot loan-quote path is not one query per call.
- Anything that needs a value as of a date uses `config.get(key, as_of=date)`.

**Admin.** Grouped, validated forms (not raw JSON), with the default shown beside the current value, a "reset to default" action, and the change history inline. Only a specific permission can edit config; changing pricing or penalties should not be open to every staff user.

**Schedules.** The Celery beat schedule reads `jobs.*` config. Use `django-celery-beat` (its tables go in the `django` schema) with a small sync step that updates the periodic tasks when a schedule setting is saved. This amends D13 ("schedule in code"): the **default** schedule is in the registry (so it is still reviewed in code), the **live** schedule is editable.

**Local and test use.** Because defaults live in the registry, the app starts against any database, including the existing `umf` DB, without a data migration. The configuration tables are new tables and belong to Django (`django` schema or a `configurations` schema), so they do not touch the Alembic-owned schemas (D3).

## What this changes elsewhere

- `generate_loan_quote.py`, the penalty service, and all tasks read config instead of settings.
- The penalty rule from [penalty-and-cadence.md](penalty-and-cadence.md) is just configuration: rate, base, cap, rounding, grace, effective date. The quotation already states that the 0.15% rate must be configurable.
- Env var names that existed only for these values are dropped from the pipeline and from the required-variable list in [security-baseline.md](security-baseline.md). A test should fail if a configurable value is read from env.
