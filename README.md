# Stockline: a multi-location inventory platform

> A secure, role-based web platform that turns point-of-sale and spreadsheet exports from
> several branches and warehouses into one place to see stock, spot shortages and coordinate
> work. Built for a family-owned tire and auto-parts business in the Philippines.

![Inventory, one location at a time](images/inventory.png)

**This repository is a showcase.** The production code, database and business data are
private. Every screenshot here is the real application, rendered with invented demo data
and a placeholder brand.

---

## The problem

The business runs several branches and warehouses. Each branch tracks stock in its own
point-of-sale system, and each warehouse keeps its own spreadsheet. Nobody could answer
simple questions without phoning around: *Do we have this size anywhere? What is running
low? Who uploaded what, and when?*

The brief: give admins, branch managers and sales staff one trustworthy view of stock,
without replacing the tools each location already uses, and keep the company's data
locked down.

## What I built

| Area | What it does |
|---|---|
| **Inventory** | Each branch and warehouse keeps its own list. Tabs switch location; search, group filters, low/out-of-stock chips, a detail panel and Excel export work per location. |
| **Upload** | A guided import for POS exports and spreadsheets: pick the sheet, match columns (or build a product name from Brand + Size + Model), preview every change, then confirm. Bad rows are listed with the reason; nothing is half-saved. |
| **Dashboard** | Stock by location, low and out-of-stock alerts, recent changes, stale-upload warnings and open tasks at a glance. |
| **Insights** | Estimates what sells, what to restock and what is slow from the changes between uploads (units only, with honest "not enough data yet" states). |
| **Tasks** | A board for restocking and follow-up work: assignees, due dates, tags, comments and per-role permissions. |
| **Users and access** | Admins create staff accounts, assign roles and locations, reset passwords and deactivate accounts. First sign-in forces a password change. |
| **Activity log** | Every change is recorded: who, what, where and when, filterable by person, location, action and date. |

### Three roles

- **Admin**: everything, including users, settings and every location.
- **Branch manager**: uploads and manages only the locations assigned to them, and sees the activity at those locations.
- **Sales agent**: read-only stock lookup and their own tasks.

## Screenshots

| | |
|---|---|
| ![Dashboard](images/dashboard.png) | ![Dashboard, dark theme](images/dashboard-dark.png) |
| **Dashboard**: alerts, stock by location, recent changes | **Dark theme** |
| ![Upload: column matching and preview](images/upload.png) | ![Insights](images/insights.png) |
| **Upload**: sheet picker, column matching, preview before saving | **Insights**: restock and fast movers |
| ![Tasks board](images/tasks.png) | ![Users and access](images/users.png) |
| **Tasks**: board with assignees and due dates | **Users and access**: roles and locations |
| ![Activity log](images/activity-log.png) | ![Product detail](images/inventory-detail.png) |
| **Activity log**: every change, filterable | **Product detail** panel |
| ![Upload preview](images/upload-preview.png) | ![Inventory](images/inventory.png) |
| **Upload preview**: nothing is saved until you confirm | **Inventory**: status chips, search and group filters |

### On mobile (dark theme)

<p align="center">
  <img src="images/dashboard-mobile-dark.png" alt="Dashboard on a phone, dark theme" width="240" />
  &nbsp;
  <img src="images/inventory-mobile-dark.png" alt="Inventory on a phone, dark theme" width="240" />
  &nbsp;
  <img src="images/tasks-mobile-dark.png" alt="Tasks on a phone, dark theme" width="240" />
</p>

<p align="center">
  <img src="images/login.png" alt="Sign-in page" width="560" />
</p>

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    UI[React 19 UI<br/>shadcn/ui + Tailwind]
  end
  subgraph Vercel["Vercel (Next.js 16)"]
    SA[Server actions<br/>role check first]
    PX[Proxy<br/>session refresh + CSP nonce]
  end
  subgraph Supabase
    AUTH[Auth]
    DB[(Postgres<br/>row-level security)]
    FN[SQL functions<br/>validated writers]
    EF[Edge Function<br/>user admin]
  end
  UI -- HTTPS only --> PX --> SA
  SA -- user's own session --> FN --> DB
  SA -- read under RLS --> DB
  SA -- admin calls --> EF --> AUTH
```

- **No browser code talks to the database.** The browser only calls server actions;
  session cookies are httpOnly.
- **Every write goes through a database function** that checks the caller's role first,
  validates every argument, rate-limits per person and writes an audit-log row.
- **Reads go through row-level security**, so a manager only ever receives what their
  role allows, whatever the app asks for.
- **Only one server function holds the admin key**: the user-management Edge Function.
  The web app runs with public keys only.

### How an upload works

```mermaid
sequenceDiagram
  actor M as Branch manager
  participant B as Browser
  participant S as Server action
  participant D as Database function
  M->>B: Choose location + file
  B->>B: Read workbook, pick sheet, match columns,<br/>validate rows (nothing leaves the browser yet)
  B->>S: Preview request (rows)
  S->>S: Role + location check
  S->>D: preview (read-only)
  D-->>M: Changes, new items, rejected rows with reasons
  M->>S: Confirm
  S->>D: apply in ONE transaction (all or nothing)
  D-->>M: Result + audit-log entry
```

## Security highlights

- **Defense in depth.** Role checks in the app, row-level security in the database, and
  validated database functions for every write. Each layer holds even if the one above it fails.
- **No direct client writes.** Signed-in users can only read under row-level security;
  changes happen through functions with `SECURITY DEFINER`, a locked `search_path`, explicit
  grants and per-person rate limits.
- **Strict Content Security Policy** with per-request nonces, HSTS, no framing, and
  `httpOnly` session cookies.
- **Login protection.** Generic error messages, a password policy (length, common-password
  and username checks), forced password change on first sign-in, edge rate limiting, and
  sign-in requests that refuse to be forwarded between routes.
- **Audit trail.** An append-only activity log, scoped per role.
- **Untrusted files are handled defensively**: size, row and column caps, inflated-range
  checks, no formulas executed, and the database re-validates every row it receives.
- **Regular audits**: dependency checks, secret scanning across the full git history, and
  a security advisor review of the database.

## Quality

| | |
|---|---|
| **Unit and integration tests** | 80+ Vitest files, close to 1,000 tests (pure logic written test-first) |
| **Database tests** | 16 SQL test files, 1,200+ checks: permissions, refusals, rate limits, arithmetic of every report, all run in a transaction that rolls back |
| **Database migrations** | 17 numbered migrations; live migrations are never edited, only followed by new ones |
| **Reviews** | Independent code and security reviews before every merge of a major feature |
| **Typed end to end** | TypeScript strict mode, generated database types, Zod validation at every boundary |

## Tech stack

**Frontend**: Next.js 16 (App Router, server actions), React 19, TypeScript, Tailwind CSS 4,
shadcn/ui, TanStack Query and Form, nuqs (URL state), Zod.

**Backend and data**: Supabase (Postgres with row-level security, Auth, Edge Functions),
PL/pgSQL, SheetJS for spreadsheet parsing.

**Tooling and hosting**: Vercel (Firewall rate limits, Git deploys), GitHub, Vitest,
oxlint and oxfmt, Husky pre-push checks.

## What I'd highlight from building it

- **Designing for messy real-world data.** Branch exports and warehouse spreadsheets never
  share a format. The importer handles multi-sheet workbooks, dated summary sheets, names
  built from several columns, negative quantities and invisible characters, and it explains
  every rejected row in plain words.
- **Changing the data model when the business told me I had it wrong.** The first version
  linked every location's items to one master catalog. In use, that created mismatches, so
  I moved to fully separate inventories per location, with a one-time data migration that
  separated shared records safely and was tested before it ran.
- **Security as a feature, not a phase.** The database enforces every permission on its
  own, so a bug in the UI cannot leak another branch's data or skip the audit log.
- **Shipping in small, tested steps**, with written plans, automated checks on every push
  and a runbook the business owner can follow.

## How it was built

I gathered the requirements with the business, made the product, architecture and
security decisions, and tested everything against real use. I built it with AI pair
programming (Claude Code), reviewing each change and verifying it with tests and
independent reviews.

## About this repository

This is a portfolio showcase: it contains no source code, no credentials and no company
data. Screenshots use invented products, locations and people. The platform itself is
private.

---

*Available to discuss the design, the security model or the data pipeline in more depth.*
