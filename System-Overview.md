# System Overview

Personal Finance Analytics is a local-first personal finance dashboard for banking, spending, pay-cycle planning, investment tracking, and market research.

The app connects to read-only financial data providers, stores the synced data in the app owner's PostgreSQL database, and renders analytics through a private Next.js dashboard. The guiding principle is that financial data should remain in the owner's own database instead of being sent to a separate analytics service.

For diagrams and implementation structure, see [Architecture](Architecture).

## What the System Does

- Links bank accounts through Plaid.
- Links brokerage accounts through SnapTrade.
- Syncs transactions, account balances, holdings, cash balances, brokerage activity, and FX-normalized investment values.
- Stores synced data in PostgreSQL through Prisma.
- Presents dashboards for net worth, cash flow, spending, transactions, investments, portfolio performance, and pay cycles.
- Provides a market intelligence layer: live quotes, price history, macro data, analyst consensus, insider trades, and SEC filings — all cached locally.
- Provides a public demo tenant backed by mock/local seed data.
- Protects private data behind GitHub OAuth and an optional `ADMIN_EMAILS` allowlist.

## Who Uses It

| User | Access | Purpose |
| --- | --- | --- |
| Account Owner | GitHub-authenticated private tenant | Connect real accounts, sync provider data, manage settings, and review financial dashboards. |
| Public Visitor | Demo tenant, no login | Explore seeded demo data without access to private provider connections or settings. |

## Main Product Areas

| Area | Purpose |
| --- | --- |
| Dashboard | High-level net worth, cash flow, account, transaction, spending, and investment summary. |
| Accounts | Plaid and SnapTrade connection status, manual sync actions, linked account visibility, and duplicate detection / untracking. |
| Transactions | Searchable and filterable transaction table with CSV export. |
| Spending Insight | Month-to-date and year-to-date category spending analysis. |
| Portfolio | Brokerage holdings, allocation, contributions, net deposits, sector breakdown, and YTD performance. |
| Portfolio — Performance | TWR and MWR performance chart derived from the canonical brokerage ledger. |
| Portfolio — Activity | Full brokerage activity log across all connected accounts. |
| Portfolio — Position Detail | Per-symbol drill-down with street consensus, dividend history, earnings, filing links, and live hero stats. |
| Markets | Live index tape, personal movers, treasury yield curve, and macro indicators. |
| Markets — Insider Trades | SEC Form 4 open-market insider transaction feed. |
| Markets — Intel | Deep-dive market intelligence panel with analyst consensus, financials, and earnings. |
| Cycles | Biweekly pay-cycle tracking, recurring expense accruals, carryover, and safe-to-sweep suggestions. |
| Budgets | Budget and savings-goal management. |
| Settings | Paycheck anchors, employer patterns, income sources, recurring expenses, savings destinations, and settlement patterns. |

## Data Flow

1. A private user signs in with GitHub OAuth.
2. The user links banking accounts through Plaid and brokerage accounts through SnapTrade.
3. Provider access tokens/secrets are encrypted before being stored.
4. Manual actions, scheduled jobs, or Plaid webhooks trigger syncs.
5. Sync logic normalizes provider data and writes tenant-scoped records to PostgreSQL.
6. Market data providers (Yahoo Finance, FRED, Finnhub, EDGAR, FMP, StatCan) are queried on demand and the results are cached in the database.
7. The Next.js app reads those records through server-side route handlers and domain services.
8. React views render dashboards, charts, tables, and workflow controls.

## System Boundaries

The application owns:

- Web UI and application routes.
- API route handlers and cron endpoints.
- Tenant resolution and authorization checks.
- Provider token storage and encryption.
- Data normalization, persistence, and analytics.
- Market intelligence cache (quotes, macro, insider trades, analyst data).
- Demo tenant seed data.

External systems provide:

- GitHub OAuth identity.
- Plaid banking data and webhooks.
- SnapTrade brokerage data and FX-related portfolio information.
- TwelveData security and symbol logos.
- Market data: Yahoo Finance, FRED, Finnhub, SEC EDGAR, FMP, Statistics Canada.
- Vercel hosting and scheduled cron triggers.

## Tenancy Model

All financial data is scoped by `tenantId`.

| Tenant Type | Meaning |
| --- | --- |
| `PERSONAL` | Private tenant used by authenticated account owners. |
| `DEMO` | Public tenant seeded with demo data for unauthenticated browsing. |

Unauthenticated visitors resolve to the demo tenant when it exists. Authenticated users resolve to the private tenant assigned to their user account.

## Sync Model

| Trigger | Source | Purpose |
| --- | --- | --- |
| Manual | UI actions on `/app/accounts` | Let the owner refresh Plaid or SnapTrade data on demand. |
| Scheduled | Vercel cron endpoints | Keep bank and brokerage data reasonably fresh without user action. |
| Webhook | Plaid webhook receiver | React to provider events such as transaction sync updates. |

Plaid syncs use cursor-based transaction updates. SnapTrade syncs refresh brokerage connections, accounts, positions, cash balances, activity, and related investment data. Market data is cached per-symbol in the database and refreshed on access when stale.

## Security Summary

- Provider tokens are encrypted with AES-256-GCM before storage.
- Plaid webhooks can be verified with ES256 JWT verification.
- Cron routes require `CRON_SECRET` through a bearer token or `x-cron-secret` header.
- Private routes require GitHub OAuth.
- Optional `ADMIN_EMAILS` restricts which GitHub-authenticated users can access private data.
- A per-request CSP nonce is generated in middleware, removing `'unsafe-inline'` from `script-src`.
- A global per-IP rate limit (300 req/min) is enforced on all API routes; sensitive endpoints have tighter per-route limits.
- Production should not run with Plaid webhook verification disabled.

## Technology Summary

| Layer | Technology |
| --- | --- |
| Frontend | Next.js App Router, React 19, TypeScript, Recharts, SCSS |
| Backend | Next.js route handlers, domain logic in `src/lib`, zod validation |
| Database | PostgreSQL with Prisma (49 models) |
| Authentication | NextAuth.js with GitHub OAuth |
| Financial Providers | Plaid, SnapTrade, TwelveData |
| Market Data | Yahoo Finance, FRED, Finnhub, SEC EDGAR, FMP, Statistics Canada |
| Testing | Vitest |
| Operations | Vercel hosting and cron, Docker Compose for local PostgreSQL |

## Current Operating Assumptions

- The app is designed for personal/local-first use, not broad public multi-customer SaaS operation.
- Provider access is read-only from the app's perspective.
- The database is the system of record for synced financial data and market data caches.
- The demo tenant should never contain real financial data.
- `SyncRun` and `SnapTradeSyncRun` records are the primary operational trail for provider syncs.
- Market data (quotes, macro, insider trades) is cached in the database; free-tier API rate limits apply to each provider.
- Performance calculations (TWR/MWR) require the canonical brokerage ledger to be populated; use `npm run backfill:cycles` or the ledger migration scripts after first linking a brokerage account.
