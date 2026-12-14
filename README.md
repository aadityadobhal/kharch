# Kharch — Personal Finance Tracker

Kharch is a student-focused personal finance and pocket-money tracker. It helps users plan a monthly allowance, record expenses, understand spending patterns, and keep track of shared expenses.

> Built as a practical project to explore product thinking, React + TypeScript application architecture, and Supabase-backed data management.

## Features

- **Safe to Spend:** estimates a daily spending allowance from the remaining budget and time in the budget period.
- **Budget management:** organize monthly budgets and fixed dues.
- **Quick expense entry:** add expenses using a lightweight text parser and quick-add workflow.
- **Transaction review inbox:** review captured transactions before adding them to the ledger.
- **Expense splitting:** track shared expenses and settlement balances.
- **Spending insights:** visualize category breakdowns and daily spending patterns.
- **Savings guidance:** surface budget-aware suggestions.
- **Authentication and demo mode:** use Supabase authentication or explore the demo experience.
- **Progressive Web App:** includes a web app manifest, service worker, and app icons.

## Tech stack

- React + TypeScript
- Vite
- Tailwind CSS
- Supabase (Auth and PostgreSQL)
- Recharts
- Vitest and Oxlint

## Screenshots

Screenshots are stored in [`docs/`](docs/).

| Dashboard | Insights | Splits |
|---|---|---|
| ![Dashboard](docs/dashboard.png) | ![Insights](docs/insights.png) | ![Splits](docs/splits.png) |

## Getting started

### Prerequisites

- Node.js (use a current LTS release)
- npm
- A Supabase project (optional for demo mode; required for account-backed data)

### Installation

```bash
git clone https://github.com/aadityadobhal/kharch.git
cd kharch
npm install
cp .env.example .env
```

### Environment variables

Add your Supabase project URL and public/publishable client key to `.env`:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLIC_ANON_OR_PUBLISHABLE_KEY
```

Never put a Supabase `service_role` key or any secret key in a `VITE_` variable. Vite exposes `VITE_` values to the browser.

### Database setup

1. Create a Supabase project.
2. Open the Supabase SQL Editor.
3. Review and run [`supabase/schema.sql`](supabase/schema.sql) in that project.
4. Configure the environment variables above.
5. Start the app:

```bash
npm run dev
```

The app will print a local development URL in the terminal.

## Available scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start Vite development server |
| `npm run build` | Type-check and create a production build |
| `npm run lint` | Run Oxlint |
| `npm test` | Run Vitest tests |
| `npm run preview` | Preview the production build locally |

## Project structure

```text
src/
  components/
    dashboard/       Budget and safe-to-spend UI
    insights/        Charts and spending insights
    layout/          App shell and authentication gate
    splits/          Shared-expense ledger
    transactions/    Expense entry and transaction review
  data/              Repository interfaces and demo/Supabase implementations
  hooks/             Finance state and authentication hooks
  lib/               Financial calculations, parsing, dates and utilities
  types/             Shared domain types
supabase/
  schema.sql         Database schema and access policies
  functions/         Edge Function source
docs/                Product screenshots
```

## Architecture notes

- UI is organized into feature-focused React components.
- Data access is separated behind repository implementations, including demo and Supabase-backed repositories.
- Financial calculations and parsing utilities live outside presentation components so they can be tested independently.
- Supabase Row Level Security is part of the data-protection model; review the policies in the SQL schema before deploying.

## Security and deployment notes

This is a student portfolio project, not a regulated financial product. Do not use it to store highly sensitive financial credentials or payment secrets.

Before deploying for real users:

- Review all Supabase RLS policies against the intended ownership model.
- Keep service-role credentials and webhook secrets server-side only.
- Validate and authenticate webhook requests, add replay/duplicate protection, and avoid placing bearer tokens in URLs.
- Make multi-step financial updates transactional where appropriate.
- Add integration tests for authentication, database policies, and transaction approval flows.
- Configure Supabase Auth redirect URLs and production environment variables for the deployment domain.

The included `.env.example` contains placeholders only. Do not commit your real `.env` file.

## Current limitations

- The project includes automated tests for core financial logic, but does not yet have comprehensive browser-level or end-to-end coverage.
- External transaction capture depends on deployment and configuration of the relevant integration; it should not be described as a direct bank connection.
- Production readiness depends on completing the security and integration checks listed above.

## Roadmap

- [ ] Add end-to-end tests for key user journeys.
- [ ] Add integration tests for Supabase repository operations and RLS behavior.
- [ ] Harden transaction capture against replay and duplicate events.
- [ ] Make related transaction and split updates atomic.
- [ ] Add accessibility checks and responsive-device regression tests.

## Contributing

This repository is primarily a personal learning and portfolio project. Bug reports and constructive suggestions are welcome through GitHub Issues.

## License

No license has been added yet. Unless a license is added, the default copyright rules apply and reuse is not automatically permitted.
