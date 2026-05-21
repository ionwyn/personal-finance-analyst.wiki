# System Overview

Personal Finance Analytics is a local-first personal finance dashboard for banking, spending, pay-cycle planning, and investment tracking.

The app connects to read-only financial data providers, stores the synced data in the app owner's PostgreSQL database, and renders analytics through a private Next.js dashboard. The guiding principle is that financial data should remain in the owner's own database instead of being sent to a separate analytics service.

For diagrams and implementation structure, see [Architecture](Architecture).

## What the System Does

- Links bank accounts through Plaid.
- Links brokerage accounts through SnapTrade.
- Syncs transactions, account balances, holdings, cash balances, and FX-normalized investment values.
- Stores synced data in PostgreSQL through Prisma.
- Presents dashboards for net worth, cash flow, spending, transactions, investments, and pay cycles.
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
| Accounts | Plaid and SnapTrade connection status, manual sync actions, and linked account visibility. |
| Transactions | Searchable and filterable transaction table with export support. |
| Spending Insight | Month-to-date and year-to-date category spending analysis. |
| Investments | Brokerage holdings, cash balances, allocation, CAD-equivalent market value, and symbol logos. |
| Cycles | Biweekly pay-cycle tracking, recurring expense accruals, carryover, and safe-to-sweep suggestions. |
| Settings | Paycheck anchors, employer patterns, recurring expenses, savings destinations, and settlement patterns. |

## Data Flow

1. A private user signs in with GitHub OAuth.
2. The user links banking accounts through Plaid and brokerage accounts through SnapTrade.
3. Provider access tokens/secrets are encrypted before being stored.
4. Manual actions, scheduled jobs, or Plaid webhooks trigger syncs.
5. Sync logic normalizes provider data and writes tenant-scoped records to PostgreSQL.
6. The Next.js app reads those records through server-side route handlers and domain services.
7. React views render dashboards, charts, tables, and workflow controls.

## System Boundaries

The application owns:

- Web UI and application routes.
- API route handlers and cron endpoints.
- Tenant resolution and authorization checks.
- Provider token storage and encryption.
- Data normalization, persistence, and analytics.
- Demo tenant seed data.

External systems provide:

- GitHub OAuth identity.
- Plaid banking data and webhooks.
- SnapTrade brokerage data and FX-related portfolio information.
- TwelveData security and symbol logos.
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

Plaid syncs use cursor-based transaction updates. SnapTrade syncs refresh brokerage connections, accounts, positions, cash balances, and related investment data.

## Security Summary

- Provider tokens are encrypted with AES-256-GCM before storage.
- Plaid webhooks can be verified with ES256 JWT verification.
- Cron routes require `CRON_SECRET` through a bearer token or `x-cron-secret` header.
- Private routes require GitHub OAuth.
- Optional `ADMIN_EMAILS` restricts which GitHub-authenticated users can access private data.
- Production should not run with Plaid webhook verification disabled.

## Technology Summary

| Layer | Technology |
| --- | --- |
| Frontend | Next.js App Router, React, TypeScript, Recharts |
| Backend | Next.js route handlers, domain logic in `src/lib`, zod validation |
| Database | PostgreSQL with Prisma |
| Authentication | NextAuth.js with GitHub OAuth |
| Financial Providers | Plaid, SnapTrade, TwelveData |
| Testing | Vitest |
| Operations | Vercel hosting and cron, Docker Compose for local PostgreSQL |

## Current Operating Assumptions

- The app is designed for personal/local-first use, not broad public multi-customer SaaS operation.
- Provider access is read-only from the app's perspective.
- The database is the system of record for synced financial data.
- The demo tenant should never contain real financial data.
- `SyncRun` and `SnapTradeSyncRun` records are the primary operational trail for provider syncs.
