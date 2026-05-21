# Glossary

This glossary defines common product, domain, integration, and implementation terms used across the Personal Finance Analytics codebase and wiki.

## Product And Domain Terms

| Term | Meaning |
| --- | --- |
| Account Owner | The GitHub-authenticated user who owns and operates the private finance dashboard. |
| Public Visitor | An unauthenticated user viewing the public demo tenant. |
| Tenant | A data boundary used to separate financial records. Most tables include `tenantId`. |
| PERSONAL Tenant | Private tenant for real owner data. Requires GitHub sign-in. |
| DEMO Tenant | Public tenant seeded with mock data. Does not require login. |
| Net Worth | The dashboard-level total of relevant cash, bank, and investment balances. |
| Cash Flow | Income and spending summarized over time, usually month-by-month. |
| Spending Insight | Category-level spending analysis for month-to-date and year-to-date views. |
| Pay Cycle | A budgeting period, currently modeled around a configurable pay frequency such as biweekly. |
| Current Cycle | The active pay cycle for the tenant based on paycheck settings and dates. |
| Cycle History | Historical pay cycles and their computed totals. |
| Recurring Expense | A regular bill or obligation that should accrue into each pay cycle. |
| Accrual | The portion of a recurring expense allocated to a pay cycle before the actual payment occurs. |
| Safe To Sweep | The estimated amount that can be moved out of checking after accounting for known obligations and buffers. |
| Sweep | Moving excess cash to savings or another destination. The app models this for planning and reconciliation. |
| Sweep Buffer | A configured safety amount left behind before calculating safe-to-sweep money. |
| Carryover | Money carried from one pay cycle into the next. |
| Fixed Savings Pull | A planned savings amount applied to a pay cycle. |
| Savings Destination | A configured pattern that identifies transfers to savings or investment accounts. |
| Settlement Pattern | A configured pattern for transactions that settle or offset another obligation, such as credit card payments. |
| Employer Merchant Pattern | A text pattern used to identify paycheck deposits. |
| Transaction Type (`txnType`) | App-level classification for a transaction, such as expense, income, savings, transfer, or settlement. |
| Category | Plaid-provided or app-derived grouping used for spending analytics. |
| Merchant | The transaction merchant name, when available from Plaid. |
| Pending Transaction | A transaction that has not fully posted yet. |
| Removed Transaction | A Plaid transaction marked as removed during cursor sync instead of being physically deleted. |
| Balance Snapshot | Immutable point-in-time account balance record. |
| Holdings | Brokerage positions in securities or cash-equivalent assets. |
| Cash Balance | Brokerage account cash amount by currency. |
| Market Value Native | Position value in the position's native currency. |
| Market Value CAD | Position value converted to Canadian dollars. |
| PnL | Profit and loss for an investment position. |
| FX Rate | Foreign exchange rate used to convert investment values between currencies. |

## Integrations

| Term | Meaning |
| --- | --- |
| Plaid | Banking data provider used for account linking, transactions, balances, and webhooks. |
| Plaid Link | Plaid's user-facing account linking flow. |
| Plaid Item | A linked financial institution connection in Plaid, stored as `PlaidItem`. |
| Plaid Account | An individual account under a Plaid item, stored as `PlaidAccount`. |
| Plaid Transaction | A bank transaction returned by Plaid, stored as `PlaidTransaction`. |
| Plaid Cursor | Sync checkpoint used by Plaid Transactions Sync to request only added, modified, or removed transaction changes. |
| Plaid Webhook | Provider event sent to the app, such as `SYNC_UPDATES_AVAILABLE`. |
| SnapTrade | Brokerage aggregation provider used for investment connections, accounts, positions, balances, and related data. |
| SnapTrade Connection | A linked brokerage authorization, stored as `SnapTradeConnection`. |
| SnapTrade Account | A brokerage account under a SnapTrade connection. |
| SnapTrade Position | A holding in a brokerage account, stored as `SnapTradePosition`. |
| SnapTrade Cash Balance | Brokerage cash amount by account and currency. |
| TwelveData | External service used for security/symbol logo images. |
| GitHub OAuth | The sole authentication provider for private access through NextAuth. |
| Vercel Cron | Scheduler that calls protected sync job endpoints. |

## Application Architecture Terms

| Term | Meaning |
| --- | --- |
| App Router | Next.js routing model used by the application under `src/app`. |
| Route Handler | Next.js API endpoint implementation under `src/app/api/*`. |
| React Server Component (RSC) | Server-rendered React component model used by Next.js App Router. |
| Domain Logic | Application service code in `src/lib`, separate from UI components and route handlers. |
| Prisma | ORM used to model and query PostgreSQL data. |
| Prisma Client | Generated database client used by the app. |
| PostgreSQL | Primary database and system of record for synced finance data. |
| zod | Runtime validation library used for request and data validation. |
| Recharts | Charting library used by dashboard and analytics views. |
| Vitest | Unit test runner used by the project. |
| Pino | Structured logging library used by the app. |
| C4 Model | Diagramming approach used by the architecture docs: Context, Containers, Components, Code. |
| Container | In C4 terms, a runnable or deployable part of the system, not necessarily a Docker container. |
| Component | In C4 terms, a significant internal building block within a container. |

## Security And Operations Terms

| Term | Meaning |
| --- | --- |
| `ADMIN_EMAILS` | Comma-separated allowlist of GitHub email addresses permitted to access private areas. |
| `CRON_SECRET` | Shared secret required by scheduled job endpoints. |
| `TOKEN_ENCRYPTION_KEY` | Key used to encrypt provider tokens and secrets before storage. |
| `METRICS_TOKEN` | Optional token protecting the metrics endpoint. |
| AES-256-GCM | Authenticated encryption mode used for stored provider tokens. |
| ES256 JWT | Elliptic-curve JWT signature algorithm used for Plaid webhook verification. |
| Bearer Token | HTTP authorization format used for cron protection: `Authorization: Bearer <secret>`. |
| Sync Run | Audit record for Plaid sync work, stored as `SyncRun`. |
| SnapTrade Sync Run | Audit record for SnapTrade sync work, stored as `SnapTradeSyncRun`. |
| Health Check | Operational endpoint used to confirm liveness or readiness. |
| Metrics Endpoint | Prometheus-style endpoint exposed at `/api/metrics`. |

## Database Model Names

| Model | Meaning |
| --- | --- |
| `Tenant` | Top-level data partition for personal and demo data. |
| `User` | NextAuth user record. |
| `Account` | NextAuth provider account record. |
| `Session` | NextAuth session record. |
| `VerificationToken` | NextAuth verification token model. |
| `PlaidItem` | Linked Plaid institution connection. |
| `PlaidAccount` | Bank account under a Plaid item. |
| `PlaidTransaction` | Bank transaction synced from Plaid. |
| `BalanceSnapshot` | Immutable captured bank account balance. |
| `SyncRun` | Plaid sync audit record. |
| `SnapTradeConnection` | Linked brokerage authorization. |
| `SnapTradeAccount` | Brokerage account under a connection. |
| `SnapTradePosition` | Investment holding in a brokerage account. |
| `SnapTradeCashBalance` | Brokerage cash balance by currency. |
| `SnapTradeSyncRun` | SnapTrade sync audit record. |
| `SnapTradeFxRate` | Cached FX conversion rate. |
| `SnapTradeSecurityLogo` | Cached logo data for investment symbols. |
| `PayCycle` | Budgeting cycle record. |
| `RecurringExpense` | Regular expense configuration. |
| `SavingsDestination` | Pattern for identifying savings transfers. |
| `SettlementPattern` | Pattern for identifying settlement transactions. |
| `UserSettings` | Tenant-level budgeting and cycle configuration. |

## Route Names

| Route | Meaning |
| --- | --- |
| `/app` | Main dashboard. |
| `/app/accounts` | Provider connection and sync status. |
| `/app/transactions` | Transaction search, filters, and export. |
| `/app/spending-insight` | Category spending analytics. |
| `/app/investments` | Brokerage and portfolio analytics. |
| `/app/cycles` | Current pay-cycle view. |
| `/app/cycles/history` | Historical pay-cycle view. |
| `/app/settings` | Private settings for cycle and classification rules. |
| `/api/jobs/plaid-sync` | Protected Plaid scheduled sync endpoint. |
| `/api/jobs/snaptrade-sync` | Protected SnapTrade scheduled sync endpoint. |
| `/api/webhooks/plaid` | Plaid webhook receiver. |
| `/api/health/live` | Liveness endpoint. |
| `/api/health/ready` | Readiness endpoint. |
| `/api/metrics` | Metrics endpoint, token-protected when configured. |
