# Environment Variables

Create local environment config:

```bash
cp .env.example .env
npm run secrets
```

Use separate generated values for `NEXTAUTH_SECRET`, `TOKEN_ENCRYPTION_KEY`, `CRON_SECRET`, and optionally `METRICS_TOKEN`.

## Quick Reference

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | **Yes** | PostgreSQL connection |
| `NEXTAUTH_URL` | **Yes** | Auth callback base URL |
| `NEXTAUTH_SECRET` | **Yes** | Session signing secret |
| `GITHUB_ID` | **Yes** | GitHub OAuth app ID |
| `GITHUB_SECRET` | **Yes** | GitHub OAuth app secret |
| `ADMIN_EMAILS` | **Yes** | Login allowlist |
| `PLAID_ENV` | **Yes** | Plaid environment tier |
| `PLAID_CLIENT_NAME` | No | Display name in Plaid Link UI |
| `PLAID_CLIENT_ID` | **Yes** | Plaid API credential |
| `PLAID_SECRET` | **Yes** | Plaid API credential |
| `PLAID_WEBHOOK_URL` | No | Required for automatic sync |
| `PLAID_VERIFY_WEBHOOKS` | No | Defaults to `false` |
| `SNAPTRADE_CLIENT_ID` | No | SnapTrade integration |
| `SNAPTRADE_CONSUMER_KEY` | No | SnapTrade integration |
| `SNAPTRADE_USER_ID` | No | SnapTrade integration |
| `SNAPTRADE_USER_SECRET_ENCRYPTED` | No | SnapTrade integration |
| `TWELVEDATA_API_KEY` | No | Security/symbol logos (TwelveData) |
| `FRED_API_KEY` | No | Macro series: yield curve, CPI, policy rate (FRED) |
| `FMP_API_KEY` | No | Financial Modeling Prep fallback provider |
| `ALPHA_VANTAGE_API_KEY` | No | Alpha Vantage fallback provider |
| `FINNHUB_API_KEY` | No | Earnings, insider trades, recommendation trends (Finnhub) |
| `TOKEN_ENCRYPTION_KEY` | **Yes** | Encrypts stored access tokens |
| `CRON_SECRET` | **Yes** | Secures the sync cron endpoint |
| `METRICS_TOKEN` | No | Secures a metrics endpoint |

---

## Core (Required)

### `DATABASE_URL`
PostgreSQL connection string used by Prisma.

```
DATABASE_URL="postgresql://finance:finance@localhost:5432/finance?schema=public"
```

For local development, the default value works with `npm run dev:db` (Docker Compose). For production, replace with your hosted PostgreSQL URL (e.g. Supabase, Neon, Railway).

---

### `NEXTAUTH_URL`
The canonical base URL of your deployment. NextAuth uses this to build OAuth callback URLs.

- Local: `http://localhost:3000`
- Production: `https://your-domain.com`

---

### `NEXTAUTH_SECRET`
A random secret used to sign and encrypt NextAuth session tokens and cookies. If this changes, all existing sessions are invalidated.

**Generate one:**
```bash
npm run secrets
```
Copy the `NEXTAUTH_SECRET` value from the output.

---

### `GITHUB_ID` and `GITHUB_SECRET`
Credentials for your GitHub OAuth application. NextAuth uses these to authenticate users via GitHub.

**How to obtain:**
1. Go to [github.com/settings/developers](https://github.com/settings/developers) → **OAuth Apps** → **New OAuth App**
2. Set **Homepage URL** to your app URL (e.g. `http://localhost:3000`)
3. Set **Authorization callback URL** to `{NEXTAUTH_URL}/api/auth/callback/github`
4. After creating the app, copy the **Client ID** → `GITHUB_ID`
5. Click **Generate a new client secret** → `GITHUB_SECRET`

---

### `ADMIN_EMAILS`
Comma-separated list of GitHub account email addresses that are allowed to sign in. Anyone not on this list is rejected at login.

```
ADMIN_EMAILS="you@example.com,partner@example.com"
```

This is your primary access control — keep it up to date.

---

## Plaid

### `PLAID_ENV`
Which Plaid environment to connect to.

| Value | Use |
|---|---|
| `sandbox` | Development/testing — fake bank credentials, no real data |
| `development` | Up to 100 real accounts, free tier |
| `production` | Live accounts, requires Plaid approval |

Start with `sandbox` during development.

---

### `PLAID_CLIENT_ID` and `PLAID_SECRET`
API credentials for your Plaid application.

**How to obtain:**
1. Sign up at [dashboard.plaid.com](https://dashboard.plaid.com)
2. Go to **Team Settings → Keys**
3. Copy your **client_id** → `PLAID_CLIENT_ID`
4. Copy the secret for your chosen environment (Sandbox / Development / Production) → `PLAID_SECRET`

---

### `PLAID_CLIENT_NAME` *(optional)*
The name shown to users inside the Plaid Link modal (e.g. "My Finance App"). Defaults to a generic name if omitted. Purely cosmetic.

---

### `PLAID_WEBHOOK_URL` *(optional, but needed for automatic sync)*
The public URL Plaid will POST webhook events to. Used to trigger automatic transaction syncs via `SYNC_UPDATES_AVAILABLE` events.

```
PLAID_WEBHOOK_URL="https://your-domain.com/api/webhooks/plaid"
```

Without this, the app still works — syncs just won't happen automatically in response to new transactions. Manual sync and the 6-hour Vercel cron job will still function.

For local development, use a tunnel like [ngrok](https://ngrok.com) or [localtunnel](https://theboroer.github.io/localtunnel-www/) to expose your local port.

---

### `PLAID_VERIFY_WEBHOOKS` *(optional)*
Set to `true` to verify the ES256 JWT signature on incoming Plaid webhook requests against Plaid's public keys. Defaults to `false`.

Recommended to enable in production. Leave `false` in local/sandbox development since tunneled URLs make key verification impractical.

---

## SnapTrade *(all optional)*

These four variables are only needed if you use the SnapTrade integration for investment account tracking. The app runs fully without them.

| Variable | Description |
|---|---|
| `SNAPTRADE_CLIENT_ID` | Your SnapTrade application client ID |
| `SNAPTRADE_CONSUMER_KEY` | Your SnapTrade consumer (signing) key |
| `SNAPTRADE_USER_ID` | The registered SnapTrade user ID |
| `SNAPTRADE_USER_SECRET_ENCRYPTED` | The user's SnapTrade secret, stored encrypted |

**How to obtain:** Sign up at [snaptrade.com](https://snaptrade.com) and create an application. `SNAPTRADE_USER_SECRET_ENCRYPTED` is written automatically by the app after the SnapTrade OAuth flow completes — you do not set it manually.

---

## Twelve Data *(optional)*

### `TWELVEDATA_API_KEY`
API key for [Twelve Data](https://twelvedata.com), used to fetch security and symbol logo images displayed next to holdings and watchlist entries.

Sign up at twelvedata.com for a free tier key.

---

## Market Data *(all optional)*

These variables enable the market intelligence layer: live quotes, macro series, insider trades, analyst consensus, and earnings data. The app runs without them, but Markets, Portfolio position pages, and the Monitor tab will show empty or degraded panels.

---

### `FRED_API_KEY`
API key for the [Federal Reserve Economic Data](https://fred.stlouisfed.org) (FRED) API. Used to fetch macro time series: treasury yield curves, CPI, the federal funds rate, and other indicators displayed in the macro panel.

Sign up at [fred.stlouisfed.org/docs/api/api_key.html](https://fred.stlouisfed.org/docs/api/api_key.html) for a free key.

---

### `FINNHUB_API_KEY`
API key for [Finnhub](https://finnhub.io). Used to fetch earnings surprises, analyst recommendation trends, insider transaction data, and company peers displayed on position and symbol pages.

Sign up at finnhub.io for a free tier key (60 req/min).

---

### `FMP_API_KEY`
API key for [Financial Modeling Prep](https://financialmodelingprep.com). Optional fallback provider for company financials. Sign up at financialmodelingprep.com for a free tier key (250 req/day).

---

### `ALPHA_VANTAGE_API_KEY`
API key for [Alpha Vantage](https://www.alphavantage.co). Optional fallback market data provider. Sign up at alphavantage.co for a free tier key.

---

> **SEC EDGAR** and **Statistics Canada** do not require API keys. EDGAR uses the first address from `ADMIN_EMAILS` as its required `User-Agent` contact string.

---

## Security

### `TOKEN_ENCRYPTION_KEY`
A 32-byte (256-bit) key used to encrypt Plaid access tokens before storing them in the database (AES-256-GCM). This is the most sensitive value in the config — anyone with this key can decrypt all stored bank credentials.

**Generate one:**
```bash
npm run secrets
```

- Never commit this value
- Changing it will break decryption of all existing stored tokens — you would need to re-link all bank accounts
- Back it up securely (e.g. a password manager)

---

### `CRON_SECRET`
Bearer token that the Vercel cron scheduler sends to authenticate requests to `POST /api/jobs/plaid-sync`. Without this, the endpoint rejects all requests.

**Generate one:**
```bash
npm run secrets
```

Set the same value in your Vercel project environment variables and in your `vercel.json` cron headers (or let Vercel inject it automatically).

---

### `METRICS_TOKEN` *(optional)*
Bearer token to authenticate access to a metrics/observability endpoint. Not required for core functionality.
