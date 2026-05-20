# Local Development

Pre-requisite:
For Compliance, Safety, and Security Reasons, this app is currently usable under local circumstances only. You must obtain and generate your own secrets through affiliated third party integrators: Plaid, SnapTrade, TwelveData, and GitHub.

Install dependencies:

```bash
npm install
```

Create local environment config:

```bash
cp .env.example .env
npm run secrets
```

Use separate generated values for `NEXTAUTH_SECRET`, `TOKEN_ENCRYPTION_KEY`, `CRON_SECRET`, and optionally `METRICS_TOKEN`.

Start Postgres and apply migrations:

```bash
npm run dev:db
npm run db:deploy
npm run db:generate
```

Seed the public demo tenant:

```bash
npm run db:seed
```

Start the app:

```bash
npm run dev
```

Open `http://localhost:3000`.

Unauthenticated users see the demo tenant at `/app`. Private settings and provider linking require GitHub OAuth.

## Environment Variables

Required for local app/database startup:

```env
DATABASE_URL="postgresql://finance:finance@localhost:5432/finance?schema=public"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET=""
TOKEN_ENCRYPTION_KEY=""
CRON_SECRET=""
```

Auth:

```env
GITHUB_ID=""
GITHUB_SECRET=""
ADMIN_EMAILS="you@example.com"
```

Plaid:

```env
PLAID_ENV="sandbox"
PLAID_CLIENT_ID=""
PLAID_SECRET=""
PLAID_WEBHOOK_URL="http://localhost:3000/api/webhooks/plaid"
PLAID_VERIFY_WEBHOOKS="false"
```

SnapTrade:

```env
SNAPTRADE_CLIENT_ID=""
SNAPTRADE_CONSUMER_KEY=""
SNAPTRADE_USER_ID=""
SNAPTRADE_USER_SECRET_ENCRYPTED=""
```

Generate the encrypted SnapTrade user secret after `TOKEN_ENCRYPTION_KEY` is set in `.env`:

```bash
npm run snaptrade:encrypt-secret
```

Paste the printed `SNAPTRADE_USER_SECRET_ENCRYPTED="..."` value into `.env`.

Optional:

```env
TWELVEDATA_API_KEY=""
METRICS_TOKEN=""
```

## Main Commands

```bash
npm run dev              # Start Next.js dev server
npm run build            # Production build
npm run start            # Start production server
npm run lint             # ESLint
npm run lint:fix         # ESLint autofix
npm run format           # Prettier write
npm run format:check     # Prettier check
npm run typecheck        # TypeScript check
npm test                 # Vitest test suite
npm run test:watch       # Vitest watch mode
```

Database:

```bash
npm run dev:db           # Start local Postgres
npm run db:migrate       # Create/apply local Prisma migration
npm run db:deploy        # Apply existing migrations
npm run db:generate      # Generate Prisma client
npm run db:studio        # Open Prisma Studio
npm run db:seed          # Seed mock demo data
```

Operational scripts:

```bash
npm run sync:plaid       # Sync all Plaid items
npm run backfill:cycles  # Generate cycles and classify historical transactions
npm run seed:demo        # Alias for mock demo seeding
npm run secrets          # Print local secret values
npm run snaptrade:encrypt-secret # Encrypt the SnapTrade user secret for .env
```

## Development Notes

- The demo seed uses local mock data, not a live Plaid sandbox item.
- Plaid transaction amounts follow Plaid convention: positive values are outflows, negative values are inflows.
- Private users are assigned to the shared `personal` tenant.
- Unauthenticated users resolve to the `demo` tenant when it exists.
- Pay-cycle classification runs during Plaid sync and can be backfilled with `npm run backfill:cycles`.
- Production must not run with `PLAID_VERIFY_WEBHOOKS=false`.