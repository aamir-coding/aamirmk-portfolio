# Production operations

The portfolio uses one Render free worker and a Vercel frontend. Phase 9 adds
optional Postgres connectivity.

Once enabled on the default branch, the **Portfolio API uptime** GitHub Actions
workflow checks `GET /api/health` every ten minutes from 09:00 through 17:50
in Asia/Kolkata every day, including Sunday. A run fails for an HTTP error or an
assistant that reports it cannot serve live answers. GitHub can delay scheduled
runs, so the API can still sleep between checks. To pause it, select the workflow
under **Actions** and choose **Disable workflow**.

## Phase 9 database setup

1. Keep the `portfolio` schema private in Supabase. Use a direct TLS connection
   or the IPv4 session pooler. Give the runtime role access to the application
   schema and tables. Keep the migration role's DDL credentials separate.
2. Set `MIGRATION_DATABASE_URL` in the migration shell and run
   `python -m alembic -c backend/alembic.ini upgrade head` from the repository root.
   Use `current` to confirm the applied revision. Supply `DATABASE_URL` to the API
   runtime. Credentials stay in the shell or hosting environment.
3. Verify the hosted [retention job](#phase-9-retention) before setting
   `ANALYTICS_IP_HASH_KEY`. With a database and key configured, the API writes
   successful questions, usage and known company opens in the background.
   The worker may drop records during a database outage or when its queue fills.
4. For local migration and write tests, set `PORTFOLIO_TEST_DATABASE_URL` to a
   disposable loopback database named `portfolio_test` and run
   `python -m pytest -c backend/pyproject.toml backend/tests/test_database.py`.
   The integration tests exercise downgrade as well as upgrade.

## Phase 9 handoff

1. Apply the database migrations before enabling handoff. Set `DATABASE_URL`,
   `TELEGRAM_BOT_TOKEN` and the intended private `TELEGRAM_CHAT_ID` in the API
   environment for hosted verification. Open the bot chat with the recipient
   account before testing delivery.
2. Submit a synthetic transcript through the card. HTTP 202 means the request
   is stored. Confirm arrival in Telegram and match the notification's UUID
   to the handoff row. Long transcripts arrive as a plain-text attachment.
3. The worker sends pending rows when the process is awake. A failed send
   records `failed`. An interruption before the status commit leaves the row
   pending. Compare notification UUIDs when a delivery may have succeeded
   before a restart.

## Phase 9 feedback and admin

1. Apply Alembic revision `0002` before using the dashboard or enabling feedback
   capture. Set a dedicated `ADMIN_TOKEN` in the API environment, distinct from
   `OPS_TOKEN`. Open `/admin` on the portfolio frontend and enter the bearer there.
2. The dashboard reads the last seven UTC days. Handoff offer rate uses
   classified questions. Known token totals count recorded usage, with unknown
   runs shown separately. The ceiling comes from API configuration.
3. Feedback appears on completed live responses queued for analytics. Keep
   hosted question capture disabled until scheduled retention is in place.
   Use synthetic questions and a test database for verification.

## Phase 9 team summaries

1. The existing Postgres `summaries` table supports this feature. Create a
   summary after two completed chat replies or a completed fit report.
   Confirm that the creation request contains only allowlisted project IDs.
2. Open `/s/<token>` in a fresh browser tab without signing in. Confirm the
   frontend and API return noindex, no-store, and no-referrer controls on the
   hosted domains. Anyone with the link can open it for 30 days.
3. Print the summary or save it as PDF. Check that the PDF fits on one page
   and includes the résumé receipts and public contact. Refresh the authored
   summary copy when the published résumé changes.

## Phase 9 durable inference quota

1. Apply Alembic revision `0003` and grant the runtime role access to
   `portfolio.quota_usage` and `portfolio.quota_grants`. Before first enabling
   `DURABLE_INFERENCE_QUOTA=true`, stop legacy quota writers and set the daily
   ceilings using the remaining account capacity after any earlier or
   independent usage. Revisit those ceilings if the account budget changes.
2. Use `AUTO_AUTHORIZE_INFERENCE=true` and a configured `GROQ_API_KEY` for
   background reservations. The requested boot cap defaults to 200 requests and
   64,000 ledger token units. Set `INFERENCE_BOOT_ALLOWANCE` as JSON with
   `requests` and `tokens` to tune it. The store clamps the automatic grant to
   the remaining daily balance under the lowest shared or model daily ceiling.
   The operator endpoint can instead request an exact grant and returns HTTP
   409 if it cannot fit or HTTP 503 if storage cannot confirm it.
3. Check readiness and `assistant_state` separately. The service stays resting
   while an automatic reservation is pending, then drains the previous minute
   for 60 seconds before admitting inference. During a database outage, the
   boot can spend its existing grant until it expires or runs out. A boot
   still waiting for a grant retries every 30 seconds. Each activated boot
   receives one grant, expiring no later than UTC midnight. A new UTC day has
   a fresh balance for new boots. To resume after midnight on a still-running
   boot, restart it with the durable configuration in place.
4. Compare the grant and daily usage rows before and after a synthetic restart.
   A clean, idle shutdown returns unused capacity. Unknown provider usage is
   charged at the attempt's full reservation. An interrupted boot or failed
   settlement can leave its full grant charged through the end of that UTC
   day. The stored amounts track application reservations and charges. Check
   actual provider usage separately.

## Phase 9 retention

Apply Alembic revision `0004`. It installs `portfolio.purge_expired_data()`.
The function deletes questions, feedback, fit usage and handoffs at 90 days and
visits after 90 days of inactivity. Removing a question also removes its
feedback. Summary links expire on read after 30 days and the job deletes their
rows once expired. It keeps the latest 90 UTC quota budget dates and the current
date. Telegram manages its separate message copies.

Enable Supabase Cron and register the daily job as the schema owner or a
maintenance role with schema usage, function execution, and the required table
read and delete privileges. The job runs inside Postgres even while Render is
asleep. Check the cron timezone and use UTC for the time shown below.

```sql
SELECT cron.schedule(
    'portfolio-retention', '20 3 * * *',
    'SELECT portfolio.purge_expired_data()'
);
```

In a hosted verification database, seed synthetic expired and current rows.
Run the function once and compare counts, then check the first successful
scheduled run in Supabase Cron History before enabling hosted collection.
Check the job history after a project pause or outage. Run cleanup once after
recovery if a scheduled run was missed. Unschedule `portfolio-retention` before
downgrading revision `0004`. [Supabase Cron quickstart](https://supabase.com/docs/guides/cron/quickstart)

## Phase 9 backup and restore

For the Supabase Free project, export a logical archive with PostgreSQL tools.
Use a direct or session-pooler connection, a `pg_dump` version at least as new
as the source server, and credentials from a private `PGPASSFILE`. Set the
connection with libpq variables (`PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`,
`PGSSLMODE=verify-full`). Supply `PGSSLROOTCERT` if your client needs the hosted
CA. Make the export from a trusted operator machine between migrations. Run
the following from a private directory on encrypted storage. Record the export
time and archive checksum, keep a protected off-site copy, and rotate old copies
under your backup retention policy. The archive contains recruiter data.
[Supabase backup guidance](https://supabase.com/docs/guides/platform/backups), [PostgreSQL password file](https://www.postgresql.org/docs/16/libpq-pgpass.html), [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)

```sh
psql -X -At -v ON_ERROR_STOP=1 -c 'SELECT version_num FROM public.portfolio_alembic_version' > portfolio.revision
pg_dump --schema=portfolio --format=custom --file=portfolio.dump
pg_restore --list portfolio.dump
```

Restore to an isolated target with no `portfolio` schema and no portfolio
migration history. Point libpq and `MIGRATION_DATABASE_URL` at that target and
confirm the database identity before running the commands. Use the recorded
revision in place of `0004` if restoring an older archive. The restore creates
the schema and tables. Alembic `stamp` records their existing revision before
applying later migrations. [pg_restore](https://www.postgresql.org/docs/18/app-pgrestore.html), [Alembic stamp](https://alembic.sqlalchemy.org/en/latest/api/commands.html#alembic.command.stamp)

```sh
pg_restore --dbname="$PGDATABASE" --single-transaction --no-owner --no-privileges portfolio.dump
python -m alembic -c backend/alembic.ini stamp 0004
python -m alembic -c backend/alembic.ini upgrade head
python -m alembic -c backend/alembic.ini check
```

Before connecting Render to the restored database:

1. Reapply the private schema and role grants for the runtime and maintenance
   roles. With `--no-privileges`, explicitly restore
   `REVOKE EXECUTE ON FUNCTION portfolio.purge_expired_data() FROM PUBLIC`.
   Run `SELECT portfolio.purge_expired_data()` and check aggregate counts.
   Register the Cron job again since the archive covers only `portfolio`.
2. Keep Telegram credentials unset until you reconcile restored pending
   handoffs against the destination chat by UUID. A backup may predate a
   successful delivery. Review the rows before enabling the worker.
3. Keep `DURABLE_INFERENCE_QUOTA=true` and `AUTO_AUTHORIZE_INFERENCE=false`
   until today's account spend and any missing grants are reconciled, or until
   the next UTC budget day. A restored snapshot can lag current provider usage.
4. Compare recent row counts and test `/api/health`, a synthetic admin read,
   and a synthetic summary link before switching traffic. Expired records
   must stay absent after cleanup. Preserve the previous database for rollback
   under the existing retention policy.

## Release and rollback

1. Open a PR to main. Require CI backend/frontend/offline eval and security checks.
2. Render must use **After CI Checks Pass**, not the default On Commit. Confirm this
   in its dashboard; Git config does not prove that the account setting is enabled.
   Vercel deployment gating must likewise be verified; protect main against merges
   with failing checks. A successful preview alone does not prove production identity.
3. Render provisions the pinned embedding model at build time, then runs
   `python -m app.release`. It verifies the committed corpus/vector/model fingerprints
   with a local query and writes ignored `backend/release.json` with Render's SHA.
   A missing model or stale artifact fails the build, rather than silently repairing it.
4. Compare `/api/health` revision with the intended Git SHA and hosting deploy record.
   Verify frontend `/release.json` too. Unknown revision is not deployment proof.
5. After a merge/deploy, check service readiness and capacity separately. A closed
   allowance is expected after a boot and is not a reason to restart the service.
6. Roll back using the provider's previous successful deploy and verify both revisions
   and asset checks again. The new process has a new boot ID and stays closed until a
   separately verified remaining allowance is authorized. Never reuse the old grant.

Official references: [Render CI gating](https://render.com/docs/deploys#automatic-deploys),
[Vercel Git deployments](https://vercel.com/docs/git),
[Render free tier](https://render.com/docs/free).

## Content changes

Public facts live in `backend/app/data/facts/`, not an invented knowledge directory.
Facts remain DRAFT until Aamir approves them; editing a file does not approve it.
For a fact change, provision model assets explicitly, run
`python scripts/generate_embeddings.py` using the cached model, review the new
manifest/vector diff, then refresh reviewed provenance and offline evidence through
the existing evaluation workflow. Never regenerate the committed index during deploy.
Run full retrieval/replay gates before merge; do not lower thresholds to get green CI.
Redeploy to load new immutable assets. Existing failed judge validation and held-out
cases are not reusable tuning evidence.

## Operator activation

`OPS_TOKEN` is a separate high-entropy credential (generate with
`secrets.token_urlsafe(32)`), configured only in Render, never Vite or browser storage.
Empty means both control methods return 404. This credential authenticates an operator;
it does not itself authorize any generation. Use HTTPS on the public Render URL,
without an Origin header; never place credentials in a URL or command history.

1. Verify actual account limits, today's remaining tokens/requests and all other
   processes sharing the key. Coordinate or stop independent usage first. Record
   that evidence privately. Settings are ceilings, not an allowance.
2. GET `/api/ops/inference` with `Authorization: Bearer <operator credential>` from
   a private operator client to read this process's boot ID. Both methods are globally
   capped at 30 calls/minute; failed authentication uses a separate bounded 30/minute
   bucket so anonymous traffic cannot exhaust operator capacity. No browser control page exists.
3. Submit an `Allowance` to POST at the same path: `boot_id`, UTC `verified_at`, UTC
   `expires_at`, integer `requests`, integer `tokens`. Verification must be at most
   60 seconds old; expiry must be later than verification and no later than next UTC
   midnight. Requests/tokens must not exceed configured shared daily ceilings and must
   deduct all prior/independent use. There are no extra fields or automatic renewals.
4. Success retains the ledger's 60-second unknown-minute drain. Duplicate/stale/foreign
   boot grants return sanitized 409. Rejections do not open a closed ledger. Expiry,
   restart, sleep or redeploy requires a newly verified boot/remaining allowance.
5. Confirm capacity via health after the drain. A ready snapshot means locally admitted
   capacity, not guaranteed provider availability or account-wide durable accounting.

Control bodies/credentials never enter application logs. All control responses, including
errors, use no-store. Allowance values are private operational evidence. No control
request or live allowance has been sent to production during implementation.

### Legacy container boot authorization (Render Free Tier)

With durable quota disabled, DRN-067's Render sleep/restart path automatically authorizes
a fresh, non-reusable boot allowance on startup when `ENVIRONMENT == "production"` and
`GROQ_API_KEY` is present (or `AUTO_AUTHORIZE_INFERENCE=True`). The allowance binds to
the container's random `boot_id`, expires at UTC midnight, and uses `warm_up_seconds=0.0`
to eliminate cold-start wait penalties. The manual operator activation protocol above remains
available for operator-driven allowance refreshes or custom quota bounds.

Under DRN-068, `tpm=32000` in `INFERENCE_SHARED_LIMITS` and
`INFERENCE_MODEL_LIMITS` accommodates grounded chat prompts and two-turn tool
calls. The ledger reserves by byte-based estimates. Verify current provider
limits and actual token usage separately.

## Proxy and hosted privacy verification

Leave `TRUST_PROXY_HEADERS=false` until the actual socket peer and header chain are
verified. Uvicorn proxy rewriting remains disabled. On Render, gather only redacted
peer/network metadata through a temporary owner-controlled diagnostic; do not enable
raw request/header logging. Verify two independent clients and forged/duplicate XFF
behavior. Configure only proven CIDRs; a syntactically valid IP is not trust evidence.

Production CORS allows only the production frontend (localhost is development only).
Preview origins must be deliberately allowlisted; do not add a wildcard. A domain
change requires matching CSP connect-src, CORS and `VITE_API_BASE_URL` changes.

Application logs contain request ID, route, status, duration and ephemeral salted IP
hash, not transcripts. Uvicorn access logs/WebSockets are disabled. Review hosted
Render/Vercel/Groq log retention and access separately; record the account's actual
retention here before launch. **Hosted retention and the first scheduled
database cleanup are still pending verification.**

## External monitoring

The provider-free CLI is `python -m app.monitoring` from backend. It makes only a
bounded GET to health and, with separate explicit consent, a metadata-only webhook.
It never sends chat, fit or judge requests. Default dry-run example:

```powershell
python -m app.monitoring --url https://aamirmk-portfolio-mlr4.onrender.com/api/health --state ../build/monitor.json
```

Run outside the API process, with one state file per URL/policy. A local exclusive
lock prevents overlapping runs; after a crash, first verify no monitor is running
before reviewing/removing its stale lock. Malformed/foreign state fails closed.
The monitor waits up to 90 seconds (including cold boot), bounds response bytes and
does not follow redirects. A 200 response must also validate ready/status/capacity.

Default policy treats resting as expected. Add `--expect-inference` only during an
operator-approved live window. Two consecutive bad checks produce one incident;
successful delivery suppresses duplicates, recovery sends immediately, and new
incidents are separated by 15 minutes. Failed delivery stays pending. Dry runs do
not acknowledge delivery. This is monitor-local bookkeeping, not durable API quota.

For an approved HTTPS JSON webhook, keep its secret URL in `ALERT_WEBHOOK_URL`
and add `--send`. Its contract is exactly `service`, `event`, `at`; a provider that
requires another body needs a reviewed adapter. No destination is preconfigured or
notification sent. Credential-bearing URLs and raw errors are never printed.
Exit codes: 0 healthy/expected resting; 1 service/capacity incident; 2 config/delivery
failure. Confirm a controlled outage, a resting transition and phone recovery delivery
before claiming monitoring is operational.

Schedule choice remains owner-controlled. Frequent polling can prevent Render sleep;
default proposal is no keep-alive and no schedule created. A 30-minute external check
preserves idle periods but has coarse detection and wakes the API; a five-minute check
reduces detection latency and changes the instance-hours policy. Record that trade-off
and check current account terms before enabling any schedule.

### Free channel example: Discord

Create a private Discord channel, open its Integrations → Webhooks, create an incoming
webhook and copy its secret URL into the monitor host's `.env` as `ALERT_WEBHOOK_URL`.
Set `ALERT_WEBHOOK_FORMAT=discord`, enable phone notifications for that private channel,
then explicitly run the monitor with `--send` against a controlled test incident.
Discord receives a fixed `content` message with mentions disabled; no IP, usage tokens,
prompt or webhook URL is included. A 2xx webhook response proves HTTP acceptance only;
verify actual phone delivery separately. Rotate the webhook if its URL is disclosed.
See [Discord incoming webhooks](https://docs.discord.com/developers/resources/webhook).
No Discord signup/channel creation/message has been performed by this implementation.

`ALERT_WEBHOOK_URL` is optional and validated as an HTTPS secret setting. The existing
HTTPX dependency supplies transport; no notifier SDK/dependency is added. The notifier
lives in `backend/app/monitoring.py` as an operational adapter, not in request handling.

Alternatively configure a free external HTTP monitor (Better Stack/UptimeRobot) for
GET `/api/health`, accepting only HTTP 200 and checking JSON `ready:true`. HTTP-only
checks do not detect unexpected resting: add a JSON-body capacity assertion or run
the supplied CLI with `--expect-inference` during approved live windows. Account-specific
free feature limits and notification destinations must be checked at setup time.

### Physical device smoke test after deployment

- On physical iOS Safari and Android Chrome, open the default Vercel URL in a new tab.
- Check 375×667/390×844-equivalent portrait and landscape: readable text, no horizontal
  page scroll, usable 44px touch targets, theme toggle and keyboard composer behavior.
- With a throttled 4G connection and API idle for 20 minutes, use an authored starter
  immediately; record wake-up duration/status, resting alternatives and status retry.
- Open the résumé PDF/source, role examples and source links; try no-JS fallback.
- Share the URL privately in WhatsApp/LinkedIn and inspect its image/title/description.
- Record device/OS/browser, network, deployment SHA, date and any failed step. Browser
  viewport emulation is automated coverage, not evidence from either physical device.
