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
| Savings Goal | A named savings target with an optional amount and timeframe. |
| Settlement Pattern | A configured pattern for transactions that settle or offset another obligation, such as credit card payments. |
| Employer Merchant Pattern | A text pattern used to identify paycheck deposits. |
| Income Source | A configured source of recurring income (paycheck, side income) used by the cycle engine. |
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
| Canonical Brokerage Ledger | A unified, provider-agnostic record of all brokerage transactions (buys, sells, dividends, deposits) used for performance calculations. Populated from SnapTrade activity via ingestion runs. |
| TWR | Time-Weighted Return. A performance metric that removes the effect of external cash flows (deposits/withdrawals), making it suitable for comparing portfolio performance against benchmarks. |
| MWR | Money-Weighted Return (internal rate of return). A performance metric that accounts for the timing and size of cash flows; reflects the actual return experienced by the investor. |
| Portfolio Performance | Computed TWR and MWR time series stored in `PortfolioPerformancePoint` and summarized in `PortfolioPerformanceSummary`. |
| YTD | Year-to-date: performance or contribution totals from the first of the current calendar year. |
| Net Deposits | Total cash deposited into brokerage accounts, used to compute contribution-adjusted returns. |
| Sector Allocation | Breakdown of portfolio holdings by GICS sector. |
| Market Intelligence | Cached per-symbol data: quotes, price history, analyst consensus, earnings, dividends, news, peers, filings, and insider trades. Stored in the `Market*` model family. |
| Watchlist | A tenant-scoped list of symbols the owner monitors. Symbols are added via typeahead search and shown with live quotes. |
| Insider Trade | An open-market buy or sell by a corporate insider (officer, director, or 10%+ shareholder) reported to the SEC on Form 4. |
| Macro Data | Broad economic indicators: yield curves, CPI, policy rates, and Canadian statistics from FRED and Statistics Canada. Stored in `MacroPoint`. |
| Tracked Account | A bank or brokerage account that is included in totals and sync operations. Accounts can be untracked (excluded) to suppress duplicates or closed accounts without deleting data. |
| Budget | A spending limit by category and period. Managed in `/app/budgets`. |
| Committed Settlement | A recorded settlement transaction for a pay cycle, used to mark an obligation as paid within the cycle engine. |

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
| SnapTrade | Brokerage aggregation provider used for investment connections, accounts, positions, balances, activity, and related data. |
| SnapTrade Connection | A linked brokerage authorization, stored as `SnapTradeConnection`. |
| SnapTrade Account | A brokerage account under a SnapTrade connection. |
| SnapTrade Position | A holding in a brokerage account, stored as `SnapTradePosition`. |
| SnapTrade Cash Balance | Brokerage cash amount by account and currency. |
| SnapTrade Activity | A brokerage transaction (buy, sell, dividend, deposit, etc.) synced from SnapTrade, stored as `SnapTradeActivity`. |
| TwelveData | External service used for security/symbol logo images. |
| Yahoo Finance | Market data provider for price history and live quotes. Accessed via `yahoo-finance2`; no API key required. |
| FRED | Federal Reserve Economic Data. Provides macro time series such as treasury yields, CPI, and the federal funds rate. Requires `FRED_API_KEY`. |
| Finnhub | Market data provider for earnings surprises, analyst recommendation trends, insider transaction data, and company peers. Requires `FINNHUB_API_KEY`. |
| SEC EDGAR | U.S. Securities and Exchange Commission filing database. Used for Form 4 insider transaction data. Public API; no key required. |
| FMP | Financial Modeling Prep. Optional fallback market data provider for financials. Requires `FMP_API_KEY`. |
| Statistics Canada (StatCan) | Canadian federal statistics agency. Provides Canadian macro data via the WDS API. No key required. |
| GitHub OAuth | The sole authentication provider for private access through NextAuth. |
| Vercel Cron | Scheduler that calls protected sync job endpoints. |

## Application Architecture Terms

| Term | Meaning |
| --- | --- |
| App Router | Next.js routing model used by the application under `src/app`. |
| Route Handler | Next.js API endpoint implementation under `src/app/api/*`. |
| React Server Component (RSC) | Server-rendered React component model used by Next.js App Router. |
| Suspense Streaming | Next.js pattern where RSC panels wrapped in `<Suspense>` stream independently, showing skeleton placeholders until their data resolves. Used across Markets, Portfolio, and Performance pages. |
| Skeleton Loading | Shimmer-animated placeholder UI shown while a Suspense boundary is loading. Defined in `src/components/shared/` and wired into the global stylesheet. |
| Domain Logic | Application service code in `src/lib`, separate from UI components and route handlers. |
| Market Data Cache | Database-backed cache for `Market*` models. Fetched on demand from external providers; stale entries trigger a background refresh. Negative caching (missing symbol flag) prevents redundant provider calls for unknown tickers. |
| Canonical Brokerage Ledger | Unified activity store (`BrokerLedger*` models) that normalizes SnapTrade activity into a provider-agnostic format used by the performance engine. |
| Performance Engine | `src/lib/investments/performance.ts` — computes TWR and MWR from the canonical ledger and market price history. |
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
| CSP Nonce | Per-request random value injected into `Content-Security-Policy` headers and `<script>` tags to replace `'unsafe-inline'` in `script-src`. Generated in `src/middleware.ts`. |
| Rate Limit | Per-IP sliding-window request throttle applied in middleware. Global cap: 300 req/min. Sensitive routes (auth, sync, webhooks) carry tighter per-route limits. |
| Sync Run | Audit record for Plaid sync work, stored as `SyncRun`. |
| SnapTrade Sync Run | Audit record for SnapTrade sync work, stored as `SnapTradeSyncRun`. |
| Ledger Ingestion Run | Audit record for brokerage ledger ingestion, stored as `BrokerLedgerIngestionRun`. |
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
| `SnapTradeFxRate` | Cached FX conversion rate from SnapTrade. |
| `SnapTradeSecurityLogo` | Cached logo data for investment symbols. |
| `SnapTradeActivity` | Brokerage activity record (buy, sell, dividend, deposit) synced from SnapTrade. |
| `BrokerLedgerEntry` | Normalized brokerage ledger event in the canonical ledger. |
| `BrokerLedgerSourceRecord` | Raw source record linked to a ledger entry for provenance. |
| `BrokerLedgerIngestionRun` | Audit record for a ledger ingestion pass. |
| `BrokerLedgerCoverage` | Tracks date coverage gaps in the canonical ledger per account. |
| `PortfolioPerformancePoint` | Daily TWR/MWR data point for the performance chart. |
| `PortfolioPerformanceSummary` | Aggregated performance summary (1M, 3M, 6M, YTD, 1Y, All). |
| `MarketProfile` | Cached company profile (sector, industry, description, country). |
| `MarketQuote` | Cached real-time or delayed quote for a symbol. |
| `MarketPriceDay` | Daily OHLCV price history for a symbol. |
| `MarketAnalyst` | Cached analyst price target and rating summary. |
| `MarketDividend` | Cached dividend payment history for a symbol. |
| `MarketEarnings` | Cached earnings surprise history. |
| `MarketEvents` | Cached upcoming earnings, split, and dividend event calendar. |
| `MarketFiling` | Cached SEC filing entry (10-K, 10-Q, 8-K, Form 4, etc.). |
| `MarketFinancials` | Cached income statement, balance sheet, and cash flow summary. |
| `MarketInsiderTx` | Cached insider transaction from SEC Form 4. |
| `MarketIntelFetch` | Metadata record tracking the last fetch time per symbol per data type. |
| `MarketNews` | Cached news article for a symbol. |
| `MarketPeers` | Cached peer/comparable company list for a symbol. |
| `MarketRecTrend` | Cached analyst recommendation trend (buy/hold/sell counts over time). |
| `WatchlistItem` | A symbol added to the tenant's watchlist. |
| `MacroPoint` | A single data point in a named macro series (yields, CPI, rates). |
| `FxRate` | Cached cross-currency exchange rate. |
| `PayCycle` | Budgeting cycle record. |
| `RecurringExpense` | Regular expense configuration. |
| `SavingsDestination` | Pattern for identifying savings transfers. |
| `SavingsGoal` | Named savings target with optional amount and timeframe. |
| `SettlementPattern` | Pattern for identifying settlement transactions. |
| `UserSettings` | Tenant-level budgeting and cycle configuration. |
| `Budget` | Spending budget by category and period. |
| `IncomeSource` | Configured recurring income source for the cycle engine. |
| `CommittedSettlement` | A recorded settlement marking an obligation as paid within a cycle. |

## Route Names

| Route | Meaning |
| --- | --- |
| `/app` | Main dashboard. |
| `/app/accounts` | Provider connection and sync status; account tracking controls. |
| `/app/transactions` | Transaction search, filters, and CSV export. |
| `/app/spending-insight` | Category spending analytics. |
| `/app/portfolio` | Portfolio overview: net worth, allocation, top holdings. |
| `/app/portfolio/holdings` | Detailed holdings table with sector and currency breakdown. |
| `/app/portfolio/contribution` | Net deposit and contribution tracking with YTD totals. |
| `/app/portfolio/activity` | Full brokerage activity log (buys, sells, dividends, deposits). |
| `/app/portfolio/performance` | TWR/MWR performance chart with benchmark comparison. |
| `/app/portfolio/[symbol]` | Per-position drill-down: street consensus, dividends, earnings, filings. |
| `/app/markets` | Live index tape, personal movers, treasury yield curve, macro panel. |
| `/app/markets/insiders` | SEC Form 4 open-market insider transaction feed. |
| `/app/markets/intel` | Market intelligence hub: analyst consensus, financials, news. |
| `/app/cycles` | Current pay-cycle view. |
| `/app/cycles/history` | Historical pay-cycle view. |
| `/app/budgets` | Budget and savings-goal management. |
| `/app/settings` | Private settings for cycle and classification rules. |
| `/api/jobs/plaid-sync` | Protected Plaid scheduled sync endpoint. |
| `/api/jobs/snaptrade-sync` | Protected SnapTrade scheduled sync endpoint. |
| `/api/webhooks/plaid` | Plaid webhook receiver. |
| `/api/health/live` | Liveness endpoint. |
| `/api/health/ready` | Readiness endpoint. |
| `/api/metrics` | Metrics endpoint, token-protected when configured. |
| `/api/watchlist` | Watchlist CRUD (tenant-scoped symbols). |
| `/api/symbols/search` | Symbol typeahead search backed by the market data cache. |
| `/api/transactions/export` | CSV export of filtered transactions. |
