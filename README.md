# Kharch — Personal Finance Tracker

Kharch is a student-focused personal finance app for tracking pocket money, expenses, budgets and shared spending. It was built around a practical question: **how much can I safely spend today without running short before the end of the month?**

## Features

- **Safe-to-Spend:** estimates a daily spending allowance from the available budget and remaining period.
- **Budget management:** track allowances, expenses and planned deductions.
- **Quick Add:** record transactions using a natural-language entry flow.
- **Spending insights:** review category breakdowns, daily trends and savings suggestions.
- **Split ledger:** keep track of shared expenses and settlements.
- **Transaction review inbox:** review detected or forwarded payment notifications before recording them.
- **Authentication and demo mode:** use an account-backed experience or explore the demo.
- **Progressive Web App:** install the app on supported devices.

## Tech stack

- React, TypeScript and Vite
- Tailwind CSS
- Supabase Auth and PostgreSQL
- Supabase Edge Functions
- Recharts
- Vitest

## Screenshots

The repository includes screenshots in `docs/`:
- `docs/dashboard.png`
- `docs/insights.png`
- `docs/splits.png`

## Getting started

### Prerequisites

- Node.js 20 or later
- npm
- A Supabase project (only required for the connected backend)

### Install

```bash
npm install
cp .env.example .env
npm run dev
```

Open the local URL printed by Vite.

### Environment variables

See `.env.example` for the required variable names. Add your own Supabase project URL and public anon key to your local `.env` file. **Never commit real credentials, service-role keys, webhook secrets, or personal financial data.**

### Supabase setup

1. Create a Supabase project.
2. Apply the SQL in `supabase/schema.sql`.
3. Configure the environment variables documented in `.env.example`.
4. Deploy and configure the Edge Function only after reviewing its authentication and webhook security settings.

## Tests and quality checks

Run the project scripts defined in `package.json`. The financial logic tests are in `src/lib/__tests__/`.

## Security notes

Kharch handles sensitive financial information. Treat this as a learning/portfolio project until the authentication, webhook, duplicate-event handling, authorization, and transaction consistency paths have been thoroughly reviewed and tested. Do not use real banking credentials or expose private payment data.

Please report vulnerabilities privately to the repository owner rather than posting exploit details publicly.

## Project status

Kharch is an actively evolving personal project. Some integrations and operational safeguards may require additional configuration before production use. Check the source and deployment settings before relying on it for important financial records.

## Author

Built as a personal project to explore full-stack development, product thinking, and practical financial tooling.
