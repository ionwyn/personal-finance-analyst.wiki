# Frontend Design

This page describes the frontend architecture, component model, loading strategy, and navigation structure.

---

## Component Organization

Source lives under `src/components/` and is split into four layers:

| Directory | Purpose |
| --- | --- |
| `actions/` | Client-side controls that trigger mutations: Plaid Link button, sync buttons, account row menus, SnapTrade actions. |
| `layout/` | App chrome: `app-shell.tsx`, `sidebar.tsx`, `topbar.tsx`. Mounted once from the app segment layout. |
| `shared/` | Reusable visual primitives: `big-number.tsx`, `charts.tsx` (Recharts wrappers), `sparkline.tsx`, `sym-logo.tsx`, skeleton loaders. |
| `features/` | Route- and domain-specific component groups (e.g., `dashboard/`, `cycles/`, `investments/`, `settings/`). |
| `ui/` | Generic UI controls exported via `ui/index.ts`: `button`, `input`, `select`, `menu`, `panel`, `page-header`, `segmented-control`, `status-pill`, `switch`, `date-range-picker`. |

---

## Rendering Model

All pages use the **Next.js App Router** with **React Server Components (RSC)** as the default.

- Data fetching happens server-side inside RSC page components and feature view components.
- Client components (`"use client"`) are used only for interactive controls (charts, menus, Plaid Link, SnapTrade OAuth flow).
- The session is resolved once in the `app/` segment layout via a cached helper and threaded to child components; individual pages do not each call `getServerSession`.

---

## Loading Strategy

### Suspense Streaming

High-latency pages (Markets, Portfolio, Performance) wrap independent data-fetching panels in `<Suspense>` boundaries. Each panel streams in separately as its data resolves, so the page shell is immediately visible and panels appear progressively.

```
Page layout renders instantly
  └─ <Suspense fallback={<PanelSkeleton />}>
        <DataPanel />   ← streams in when data is ready
```

### Skeleton Loading

Skeleton components (`src/components/shared/`) provide shimmer-animated placeholders that match the shape of the real UI. They are used as:

- `Suspense` fallbacks for RSC panels that fetch from the database or external providers.
- Fallbacks for dynamically imported client components (`next/dynamic`).

Skeleton styles are defined in a global SCSS partial loaded at app startup.

### Lazy-loaded Client Components

Heavy client-only components (Plaid Link, market charts) are loaded with `next/dynamic` so they are not included in the initial page bundle. A skeleton is shown until the dynamic import resolves.

---

## Navigation

### Sidebar

The primary navigation is a collapsible sidebar (`src/components/layout/sidebar.tsx`).

- **Grouped sections:** nav items are organized into logical groups (Banking, Portfolio & Markets, Planning, Settings).
- **Collapsible:** the sidebar can be collapsed to icon-only mode; the collapse state is preserved across navigation.
- A collapse button and dividers between groups are placed to maintain visual clarity in both expanded and collapsed states.

### Mobile

The sidebar collapses to a bottom tab bar on small screens. Breakpoints are defined in SCSS variables:

| Variable | Value | Use |
| --- | --- | --- |
| `sm760` | 760px | Compact/mobile breakpoint |
| `tablet` | 1024px | Tablet breakpoint |
| `desktop` | 1280px | Full-width desktop |

---

## Charts

Charts are built with **Recharts 3** wrapped in thin helpers in `src/components/shared/charts.tsx`:

| Chart | Use |
| --- | --- |
| `CashflowChart` | Monthly income vs. spending bar chart (dashboard). |
| `CategoryDonutChart` | Spending by category (dashboard, spending insight). |
| `BalanceLineChart` | Account balance over time (dashboard). |
| `SparklineChart` | Mini trend line for individual metrics. |

All charts initialize with explicit dimensions to avoid a `0×0` viewport race condition during RSC hydration.

Market-specific charts (price history, yield curve, performance) are defined inside the relevant `features/` directories and lazy-loaded.

---

## Key Conventions

- Page headers use `<PageHeader>` from `ui/page-header.tsx` for consistent title and action placement.
- Data panels use `<Panel>` from `ui/panel.tsx` for consistent card styling.
- Currency and date formatting uses shared helpers from `src/lib/format.ts` — do not inline `Intl` calls in components.
- Amount sign convention: **positive = outflow/expense, negative = inflow/income** (Plaid convention). Format helpers handle sign-aware display.
