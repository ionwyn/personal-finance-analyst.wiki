# Operational Runbook

Day-to-day and break-glass procedures for running the Personal Finance Analytics dashboard.

---

## Routine Operations

### Check Sync Health

Sync failures are logged in `SyncRun` (Plaid) and `SnapTradeSyncRun` (SnapTrade). Query the database directly or use Prisma Studio:

```bash
npm run db:studio
```

Look for rows where `status = 'ERROR'`. The `errorCode` and `errorMessage` columns identify the root cause.

### Trigger a Manual Sync

**From the UI:** Go to `/app/accounts` and click the **Sync** button next to the relevant connection.

**From the command line (Plaid):**

```bash
npm run sync:plaid
```

**SnapTrade** does not have a standalone CLI sync script; trigger via the UI or a direct POST to `/api/snaptrade/sync` with a valid session cookie.

### Rotate Secrets

Generate new values:

```bash
npm run secrets
```

| Secret | Rotation impact |
| --- | --- |
| `NEXTAUTH_SECRET` | All active user sessions are invalidated immediately. |
| `TOKEN_ENCRYPTION_KEY` | **All stored provider tokens become unreadable.** Users must re-link all Plaid items and SnapTrade connections. Coordinate carefully. |
| `CRON_SECRET` | Update in both the app environment and the Vercel cron configuration simultaneously. |

### Add or Remove Allowed Users

Edit `ADMIN_EMAILS` in the deployment environment. Changes take effect on the next sign-in attempt. Existing sessions for removed emails remain valid until they expire.

---

## Brokerage Ledger and Performance

### First-Time Setup After Linking a Brokerage

The canonical ledger and performance points are not populated automatically on initial account link. Run the migration script after a SnapTrade account is connected and synced:

```bash
npx ts-node scripts/migrate-broker-ledger.ts
```

Then verify ledger coverage:

```bash
npx ts-node scripts/reconcile-ledger.ts
```

And check performance output:

```bash
npx ts-node scripts/check-performance.ts
```

### Import a Wealthsimple Export

If you have a CSV export from Wealthsimple (or another broker), import it into the ledger:

```bash
npx ts-node scripts/import-ws-export.ts <path-to-csv>
```

Then re-run the performance check.

### Clear and Rebuild Market History Cache

If market price history is stale or corrupt for a symbol:

```bash
npx ts-node scripts/clear-market-cache.ts <SYMBOL>
```

The next time the symbol is viewed, the app will re-fetch from Yahoo Finance.

---

## Market Data

### Cache Freshness

The `MarketIntelFetch` table tracks the last fetch time per symbol per data type. Stale entries trigger a provider re-fetch on the next page view. There is no manual command to force a global refresh; clear individual symbols using the script above if needed.

### Provider Rate Limits (Free Tiers)

| Provider | Approximate limit |
| --- | --- |
| Yahoo Finance | No key; fair-use rate limit (no hard ceiling published) |
| FRED | 120 req/min with `FRED_API_KEY` |
| Finnhub | 60 req/min on free tier |
| SEC EDGAR | 10 req/sec (EDGAR public policy) |
| FMP | 250 req/day on free tier |
| Statistics Canada | No published limit; use sparingly |

The app uses negative caching (a "not found" flag) to avoid hammering providers for unknown or unsupported symbols.

---

## Database

### Apply Pending Migrations

```bash
npm run db:deploy
```

Run this after pulling schema changes from the repository.

### Generate Prisma Client After Schema Changes

```bash
npm run db:generate
```

This is also run automatically before `npm run dev` and `npm run build`.

### Inspect the Database

```bash
npm run db:studio
```

Opens Prisma Studio on `localhost:5555`.

### Seed the Demo Tenant

```bash
npm run db:seed
```

or

```bash
npm run seed:demo
```

The demo seed writes mock data for the public tenant. It does not require Plaid or SnapTrade credentials.

### Backfill Pay Cycles

If historical transactions exist but cycles have not been generated:

```bash
npm run backfill:cycles
```

---

## Demo Environment

The `DEMO` tenant is public (no login required). It should be seeded with mock data only — never link real accounts or import real data under the demo tenant.

To reset and re-seed:

```bash
# Drop and re-seed (destructive — only do this in local/staging)
npm run db:migrate  # optionally reset if needed
npm run db:seed
```

---

## Incident Procedures

### Plaid Item in ERROR State

1. Check `PlaidItem.status` and `SyncRun.errorCode` to identify the error type.
2. Common causes: expired item (user must re-authenticate through Plaid Link), institution outage, or API credential problem.
3. Re-authentication: the UI renders an **Update Account** button for items in `ERROR` state; clicking it launches Plaid Link in update mode.
4. Do not trigger syncs against an `ERROR` item without first resolving the underlying cause.

### SnapTrade Connection Expired

1. SnapTrade connections expire when the brokerage OAuth token lapses.
2. The user must re-authorize through the SnapTrade connection flow on `/app/accounts`.
3. Existing positions and activity data are preserved; new data resumes after re-authorization.

### Rate Limit Triggered

If the global rate limit fires unexpectedly (HTTP 429), check for:

- Automated scripts or monitoring tools hitting the API without proper backoff.
- A single client IP behind a NAT proxy being misidentified as the source.

The in-process rate limiter resets per the window interval (60 seconds) and requires no manual intervention.
