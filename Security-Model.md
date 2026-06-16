# Security Model

This page describes the security controls currently implemented in the application. Open items (distributed rate limiting, CSRF tokens, field-level encryption, production fail-closed for `ADMIN_EMAILS`) are tracked as GitHub issues.

---

## Authentication

**Provider:** GitHub OAuth via NextAuth.js. No username/password authentication exists.

**Access control:** The `ADMIN_EMAILS` environment variable is a comma-separated allowlist of GitHub account emails. If the list is non-empty, only addresses on it may sign in. If the list is empty, any valid GitHub user can sign in — this is intentional for local development but **must be configured in production**.

**Session storage:** NextAuth session cookies, signed with `NEXTAUTH_SECRET`. Changing this secret invalidates all active sessions.

**Tenant binding:** On sign-in, the NextAuth callback resolves the user's tenant. All subsequent data access is scoped to `tenantId`. There is no cross-tenant data access in any route handler or domain service.

---

## Provider Token Encryption

Plaid access tokens and SnapTrade user secrets are encrypted before being written to the database.

**Algorithm:** AES-256-GCM with a random 12-byte IV per encryption.

**Key:** `TOKEN_ENCRYPTION_KEY` (32 bytes). This value must be kept secret and backed up securely. Losing it makes all stored tokens unrecoverable, requiring re-linking all accounts.

**Implementation:** `src/lib/security/token-crypto.ts` — `encryptToken()` / `decryptToken()`.

**What is NOT encrypted:** Transaction records, account names, balance snapshots, and raw provider payloads are stored in plaintext columns. Field-level encryption for these records is tracked as a future improvement (see open issue #13).

---

## Content Security Policy

A per-request `Content-Security-Policy` header is generated in `src/middleware.ts` and applied to every page response.

**Nonce-based `script-src`:** A 128-bit random nonce is generated per request and injected into the CSP header and into the `x-nonce` request header (which Next.js uses to stamp its own framework scripts). This removes `'unsafe-inline'` from `script-src`.

**Current directives:**

| Directive | Value |
| --- | --- |
| `default-src` | `'self'` |
| `script-src` | `'self' 'nonce-<random>'` + `cdn.plaid.com` (+ `'unsafe-eval'` in dev only) |
| `style-src` | `'self' 'unsafe-inline'` — required because React/Recharts emit inline `style=""` attributes |
| `img-src` | `'self' data: blob: https://avatars.githubusercontent.com` |
| `connect-src` | `'self'` + `*.plaid.com`, `*.snaptrade.com`, `api.github.com` |
| `frame-src` | `*.plaid.com`, `*.snaptrade.com` (Plaid Link and SnapTrade OAuth pop-ups) |
| `frame-ancestors` | `'none'` — prevents clickjacking |
| `object-src` | `'none'` |

---

## Rate Limiting

A per-IP sliding-window rate limiter is enforced in `src/middleware.ts` for all `/api/*` routes (health endpoints excluded).

**Global cap:** 300 requests per minute per IP. This protects routes that do not have their own tighter limit.

**Per-route limits (examples):** Auth, webhook, and sync endpoints carry limits of 10–30 requests per minute to protect expensive provider calls and sensitive operations.

**Implementation:** In-process `Map`-based store (`src/lib/rate-limit.ts`). This is sufficient for single-process or local deployments. **It is not shared across serverless instances or multiple processes** — distributed enforcement (Redis/edge WAF) is tracked as a future improvement (see open issue #11).

---

## Webhook Verification

Plaid webhooks are delivered to `/api/webhooks/plaid`.

**Signature:** Plaid signs webhooks with an ES256 JWT. The app verifies the signature against Plaid's public keys using the `jose` library.

**Configuration:** Set `PLAID_VERIFY_WEBHOOKS=true` in production. The default is `false` to simplify local development (tunneled URLs make key pinning impractical in sandbox).

**Do not disable in production.** An unverified webhook endpoint can be spoofed to trigger unauthorized syncs.

---

## Cron Endpoint Protection

Scheduled sync jobs (`/api/jobs/plaid-sync`, `/api/jobs/snaptrade-sync`) require:

```
Authorization: Bearer $CRON_SECRET
```

or

```
x-cron-secret: $CRON_SECRET
```

Requests missing or providing an incorrect secret receive a `401` response. Set the same value in both the app environment and the Vercel cron job configuration.

---

## API Origin Validation

Custom mutating API routes validate the `Origin` request header to reduce CSRF risk for browser-originated requests. This is a defense-in-depth measure alongside cookie `SameSite` controls.

**Limitation:** Origin checks are not a substitute for dedicated CSRF tokens. Per-session CSRF token protection for cookie-authenticated mutations is tracked as a future improvement (see open issue #12).

---

## SEC EDGAR Contact Header

The EDGAR API requires a descriptive `User-Agent` header identifying the client. The app derives the contact string from `ADMIN_EMAILS`:

```
personal-finance-dashboard/1.0 (<first-admin-email>)
```

Ensure `ADMIN_EMAILS` is set in production so EDGAR requests are not sent with a generic contact string.

---

## Open Security Items (GitHub Issues)

| Issue | Title | Status |
| --- | --- | --- |
| #8 | Fail closed when `ADMIN_EMAILS` is missing in production | Open |
| #11 | Replace in-memory rate limiting with distributed enforcement | Open |
| #12 | Add CSRF token protection for custom mutating APIs | Open |
| #13 | Minimize and encrypt stored financial records | Open |
