# Architecture

Local-first personal finance dashboard. Users link bank accounts (Plaid) and brokerage accounts (SnapTrade); transactions, balances and positions sync into a local PostgreSQL database, and a Next.js frontend renders interactive analytics. No financial data leaves your own database.

Documented with the [C4 model](https://c4model.com): **Context → Containers → Components → Code**.

**Stack:** Next.js 16 (App Router) · React 19 · TypeScript 6 · Prisma 7 · PostgreSQL 16 · NextAuth 4 · Recharts 3 · Vitest 4 · Vercel (hosting + cron) · Docker (local DB)

---

## Level 1 — System Context

Who uses the system and the external systems it depends on.

```mermaid
flowchart LR
    owner["👤 Account Owner<br/><i>[Person]</i><br/>GitHub-authenticated"]
    visitor["👤 Public Visitor<br/><i>[Person]</i><br/>demo, no login"]

    system{{"Personal Finance Analytics<br/><i>[Software System]</i><br/>Next.js dashboard · multi-tenant<br/>(PERSONAL + DEMO)"}}

    github["GitHub OAuth<br/><i>[External]</i><br/>identity provider"]
    plaid["Plaid<br/><i>[External]</i><br/>banking aggregation"]
    snaptrade["SnapTrade<br/><i>[External]</i><br/>brokerage aggregation"]
    twelve["TwelveData<br/><i>[External]</i><br/>security/symbol logos"]
    vercel["Vercel<br/><i>[Platform]</i><br/>hosting + cron scheduler"]

    subgraph marketdata["Market Data Providers"]
        yahoo["Yahoo Finance<br/><i>[External]</i><br/>price history · quotes"]
        fred["FRED · Federal Reserve<br/><i>[External]</i><br/>macro series · yield curve"]
        finnhub["Finnhub<br/><i>[External]</i><br/>earnings · insider trades · peers"]
        edgar["SEC EDGAR<br/><i>[External]</i><br/>Form 4 insider filings"]
        fmp["FMP<br/><i>[External]</i><br/>financials fallback"]
        statcan["Statistics Canada<br/><i>[External]</i><br/>Canadian macro data"]
    end

    owner -->|"views dashboards (HTTPS)"| system
    visitor -->|"browses public demo"| system
    system -.->|"OAuth sign-in"| github
    system <-->|"link banks · sync txns + balances"| plaid
    system <-->|"brokerage positions · FX rates"| snaptrade
    system -->|"fetch security logos"| twelve
    system -->|"price history · quotes"| yahoo
    system -->|"macro series · curves"| fred
    system -->|"earnings · insider data"| finnhub
    system -->|"Form 4 filings"| edgar
    system -->|"financials fallback"| fmp
    system -->|"Canadian macro"| statcan
    vercel -->|"hosts + triggers cron (6h)"| system

    classDef person fill:#1e293b,stroke:#94a3b8,color:#fff
    classDef sys fill:#064e3b,stroke:#34d399,color:#fff
    classDef ext fill:#1e293b,stroke:#94a3b8,color:#fff
    classDef identity fill:#881337,stroke:#fb7185,color:#fff
    classDef platform fill:#78350f,stroke:#fbbf24,color:#fff
    classDef market fill:#1e3a5f,stroke:#60a5fa,color:#fff

    class owner,visitor person
    class system sys
    class plaid,snaptrade,twelve ext
    class github identity
    class vercel platform
    class yahoo,fred,finnhub,edgar,fmp,statcan market
```

---

## Level 2 — Containers

The runnable/deployable units inside the system and how they communicate.

```mermaid
flowchart TB
    user["👤 User<br/><i>[Person]</i> · browser"]

    subgraph sysbound["Personal Finance Analytics — System Boundary"]
        direction TB
        web["Web Frontend<br/><i>[Container]</i> Next.js RSC + React 19<br/>Recharts · react-aria · SCSS"]
        api["API Application<br/><i>[Container]</i> Route Handlers<br/>REST + webhooks · zod"]
        jobs["Background Sync Jobs<br/><i>[Container]</i> cron endpoints<br/>/api/jobs/plaid · snaptrade"]
        domain["Domain Logic (src/lib)<br/><i>[Container]</i><br/>analytics · plaid · snaptrade · cycles<br/>investments · spending · market-data · security"]
        db[("PostgreSQL 16<br/><i>[Container]</i> 49 Prisma models<br/>Docker · tenant-scoped")]
    end

    github["GitHub OAuth<br/><i>[External]</i>"]
    plaid["Plaid<br/><i>[External]</i>"]
    snaptrade["SnapTrade<br/><i>[External]</i>"]
    twelve["TwelveData<br/><i>[External]</i>"]
    marketdata["Market Data Providers<br/><i>[External]</i><br/>Yahoo · FRED · Finnhub · EDGAR · FMP · StatCan"]
    vercel["Vercel Cron<br/><i>[Platform]</i> every 6h"]

    user -->|"HTTPS"| web
    web -->|"fetch / JSON"| api
    api -->|"calls"| domain
    jobs -->|"calls"| domain
    domain -->|"Prisma 7 (@prisma/adapter-pg)"| db

    github -.->|"NextAuth OAuth"| api
    plaid -->|"webhook (JWT-verified)"| api
    domain -->|"REST (https)"| plaid
    domain -->|"REST (https)"| snaptrade
    domain -->|"REST (https)"| twelve
    domain -->|"REST (https)"| marketdata
    vercel -->|"cron POST (bearer)"| jobs

    classDef person fill:#1e293b,stroke:#94a3b8,color:#fff
    classDef frontend fill:#083344,stroke:#22d3ee,color:#fff
    classDef backend fill:#064e3b,stroke:#34d399,color:#fff
    classDef database fill:#4c1d95,stroke:#a78bfa,color:#fff
    classDef ext fill:#1e293b,stroke:#94a3b8,color:#fff
    classDef identity fill:#881337,stroke:#fb7185,color:#fff
    classDef platform fill:#78350f,stroke:#fbbf24,color:#fff

    class user person
    class web frontend
    class api,jobs,domain backend
    class db database
    class plaid,snaptrade,twelve,marketdata ext
    class github identity
    class vercel platform
```

---

## Level 3 — Components

Inside the API + Domain Logic containers: route handlers, domain services, cross-cutting concerns, and data access.

```mermaid
flowchart TB
    subgraph routes["Route Handlers — src/app/api/*"]
        direction LR
        r_auth["Auth<br/>[...nextauth]"]
        r_plaid["Plaid<br/>link/exchange/sync/track"]
        r_snap["SnapTrade<br/>login/conn/logos/track"]
        r_cycles["Cycles<br/>discovery/sweep/settlements"]
        r_settings["Settings<br/>expenses/savings/budgets/income"]
        r_webhook["Webhooks<br/>plaid (JWT)"]
        r_market["Market<br/>watchlist/symbols/search"]
        r_ops["Jobs + Ops<br/>cron · health · metrics"]
    end

    subgraph services["Domain Services — src/lib/*"]
        direction LR
        s_analytics["analytics<br/>dashboard data"]
        s_plaid["plaid<br/>sync/normalize"]
        s_snap["snaptrade<br/>sync/fx/logo/activity"]
        s_invest["investments<br/>analytics/fx/performance"]
        s_cycles["cycles<br/>accrual engine ▸L4"]
        s_spending["spending<br/>insight/classify"]
        s_market["market-data<br/>intel/macro/providers"]
        s_tenant["tenant<br/>scoping/lookup"]
    end

    subgraph xcut["Cross-cutting & Security"]
        direction LR
        x_crypto["token-crypto<br/>AES-256-GCM"]
        x_auth["auth (NextAuth)<br/>ADMIN_EMAILS allowlist"]
        x_jwt["webhook verify<br/>ES256 JWT (jose)"]
        x_http["http · env · cron<br/>guards · zod · bearer"]
        x_rl["rate-limit<br/>per-IP sliding window"]
        x_csp["middleware CSP<br/>per-request nonce"]
        x_log["logger<br/>Pino structured"]
    end

    subgraph data["Data Access"]
        direction LR
        prisma["Prisma Client<br/>singleton · adapter-pg"]
        pg[("PostgreSQL 16<br/>49 models")]
    end

    routes -->|"invoke services"| services
    services -.->|"encrypt / authorize / log"| xcut
    services -->|"Prisma queries"| prisma
    prisma --> pg

    classDef backend fill:#064e3b,stroke:#34d399,color:#fff
    classDef security fill:#881337,stroke:#fb7185,color:#fff
    classDef database fill:#4c1d95,stroke:#a78bfa,color:#fff

    class r_auth,r_plaid,r_snap,r_cycles,r_settings,r_webhook,r_market,r_ops backend
    class s_analytics,s_plaid,s_snap,s_invest,s_cycles,s_spending,s_market,s_tenant backend
    class x_http,x_rl,x_csp,x_log backend
    class x_crypto,x_auth,x_jwt security
    class prisma,pg database
```

> `▸L4` — the `cycles` service is expanded in the Code diagram below.

---

## Level 4 — Code: Cycles Accrual Engine (`src/lib/cycles`)

Module dependency graph for the pay-cycle budgeting engine. Arrows mean **"depends on / calls"**. Modules with `.test.ts` have Vitest coverage.

```mermaid
flowchart TB
    subgraph entry["Entry points (called by route handlers / cron)"]
        direction LR
        getCurrent["getCurrentCycle.ts"]
        getHistory["getCycleHistory.ts"]
        discovery["discovery.ts ✓test"]
        sweep["sweepReconcile.ts"]
    end

    subgraph core["Core operations"]
        direction LR
        generate["generate.ts ✓test"]
        classify["classify.ts ✓test"]
        reclassify["reclassify.ts"]
        accrual["accrual.ts ✓test"]
        recompute["recomputeTotals.ts"]
        close["close.ts"]
    end

    subgraph support["Support & queries"]
        direction LR
        safe["safeToSweep.ts ✓test"]
        breakdown["getSpendingBreakdown.ts"]
        settings["getSettings.ts"]
        context["context.ts (shared loader)"]
    end

    subgraph foundation["Foundation"]
        direction LR
        types["types.ts (shared model types)"]
        seed["seed.ts (fixtures)"]
    end

    getCurrent --> context
    getCurrent --> generate
    getCurrent --> classify
    getCurrent --> accrual
    getCurrent --> recompute
    getHistory --> recompute
    getHistory --> breakdown
    discovery --> classify
    sweep --> safe
    sweep --> close
    close --> safe
    close --> recompute
    reclassify --> classify
    generate --> context
    classify --> context
    accrual --> context
    recompute --> context
    context --> settings

    core --> types
    support --> types
    entry --> types

    classDef entryc fill:#083344,stroke:#22d3ee,color:#fff
    classDef corec fill:#064e3b,stroke:#34d399,color:#fff
    classDef foundc fill:#4c1d95,stroke:#a78bfa,color:#fff

    class getCurrent,getHistory,discovery,sweep entryc
    class generate,classify,reclassify,accrual,recompute,close,safe,breakdown,settings,context corec
    class types,seed foundc
```

---

## Database Models

49 Prisma models, all tenant-scoped where applicable.

| Group | Models |
| --- | --- |
| **Core / Auth** | `Tenant` (PERSONAL/DEMO), `User`, `Account`, `Session`, `VerificationToken` |
| **Plaid** | `PlaidItem`, `PlaidAccount`, `PlaidTransaction`, `BalanceSnapshot`, `SyncRun` |
| **SnapTrade** | `SnapTradeConnection`, `SnapTradeAccount`, `SnapTradePosition`, `SnapTradeCashBalance`, `SnapTradeSyncRun`, `SnapTradeFxRate`, `SnapTradeSecurityLogo`, `SnapTradeActivity` |
| **Brokerage Ledger** | `BrokerLedgerEntry`, `BrokerLedgerSourceRecord`, `BrokerLedgerIngestionRun`, `BrokerLedgerCoverage` |
| **Portfolio Performance** | `PortfolioPerformancePoint`, `PortfolioPerformanceSummary` |
| **Market Intelligence** | `MarketProfile`, `MarketQuote`, `MarketPriceDay`, `MarketAnalyst`, `MarketDividend`, `MarketEarnings`, `MarketEvents`, `MarketFiling`, `MarketFinancials`, `MarketInsiderTx`, `MarketIntelFetch`, `MarketNews`, `MarketPeers`, `MarketRecTrend`, `WatchlistItem`, `MacroPoint`, `FxRate` |
| **Budgeting** | `PayCycle`, `RecurringExpense`, `SavingsDestination`, `SavingsGoal`, `SettlementPattern`, `UserSettings`, `Budget`, `IncomeSource`, `CommittedSettlement` |

---

## External Integrations

| Service | Purpose | Notes |
| --- | --- | --- |
| **Plaid** | Bank linking, transaction & balance sync, webhooks | `plaid-node` 42 · cursor-based sync |
| **SnapTrade** | Brokerage positions, cash balances, activity, FX rates | `snaptrade-typescript-sdk` 9 · axios pinned (vuln patch) |
| **TwelveData** | Security/symbol logo images | host-allowlisted (`api.twelvedata.com`, `logo.twelvedata.com`) |
| **Yahoo Finance** | Price history, live quotes, analyst consensus, dividends | `yahoo-finance2` · no API key required |
| **FRED** | Macro series: yield curve, CPI, policy rate, treasury yields | `FRED_API_KEY` required · cached in `MacroPoint` |
| **Finnhub** | Earnings surprises, recommendation trends, insider trades, peers | `FINNHUB_API_KEY` optional · cached in `Market*` models |
| **SEC EDGAR** | Form 4 insider transaction filings | Public API · `ADMIN_EMAILS` used for User-Agent contact |
| **FMP** | Financial Modeling Prep: financials fallback | `FMP_API_KEY` optional |
| **Statistics Canada** | Canadian macro data (StatCan WDS API) | No API key · cached in `MacroPoint` |
| **GitHub OAuth** | Sign-in (sole NextAuth provider) | Access gated by `ADMIN_EMAILS` allowlist |
| **Vercel** | Hosting + cron scheduling | Plaid sync every 6h at :00, SnapTrade at :30 |

---

## Security

- **Token encryption** — Plaid/SnapTrade access tokens stored with AES-256-GCM (`src/lib/security/token-crypto.ts`).
- **Webhook verification** — Plaid webhooks verified via ES256 JWT against Plaid's public keys (`jose`).
- **Cron protection** — `Authorization: Bearer $CRON_SECRET` (or `x-cron-secret`) on job endpoints.
- **CSP nonce** — Per-request `Content-Security-Policy` nonce generated in middleware, injected into all page responses; `'unsafe-inline'` removed from `script-src`.
- **Rate limiting** — Global 300 req/min per-IP sliding-window cap on all `/api/*` routes (middleware), plus tighter per-route limits (10–30/min) on sensitive endpoints.
- **Multi-tenancy** — All data scoped by `tenantId`; PERSONAL tenants require GitHub sign-in, DEMO is public.

---

## Sync Triggers

| Trigger | Path | Cadence |
| --- | --- | --- |
| Manual | UI "Sync" button on `/app/accounts` | on demand |
| Scheduled | Vercel cron → `POST /api/jobs/plaid-sync` · `/api/jobs/snaptrade-sync` | every 6 hours |
| Webhook | Plaid `SYNC_UPDATES_AVAILABLE` → `/api/webhooks/plaid` | event-driven |
