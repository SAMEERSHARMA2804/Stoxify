# Stoxify — Behavioural Stock Recommendation Platform

Stoxify is a full-stack React, TypeScript, Express and PostgreSQL application for exploring stock data and generating preference-aware stock recommendations.

## Tech stack

- Frontend: React, Vite, TypeScript, Tailwind CSS
- Backend: Node.js, Express
- Database: PostgreSQL with Drizzle ORM
- Authentication: Replit OpenID Connect integration

## Run locally

Requirements: Node.js 20 or newer and a PostgreSQL database.

```bash
git clone https://github.com/SAMEERSHARMA2804/Stoxify.git
cd Stoxify
npm install
```

Create a local `.env` file and configure the required environment variables:

```env
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE
SESSION_SECRET=replace-with-a-long-random-secret
REPL_ID=your-replit-oidc-client-id
```

The authentication integration uses Replit's OIDC issuer by default. For a custom issuer, set `ISSUER_URL` as well. Configure the matching Replit OIDC application and callback domain before using login.

Push the Drizzle schema to the configured database:

```bash
npm run db:push
```

Start the development server:

```bash
npm run dev
```

Open the local URL printed in the terminal (the default port is 5000).

## Production build

```bash
npm run check
npm run build
npm start
```

The production build serves the compiled frontend and API from the Express server. Set `NODE_ENV=production`, `PORT`, and the required database/authentication environment variables in the hosting provider.

## Important deployment notes

- A PostgreSQL database is required; the app does not run without `DATABASE_URL`.
- Login requires a configured Replit OIDC client and valid `REPL_ID` / `SESSION_SECRET` values.
- Never commit real credentials or a populated `.env` file.
- Hosting the code does not provision a database or configure an OIDC application automatically.

## License

MIT

## Quality checks

[![Node.js CI](https://github.com/SAMEERSHARMA2804/Stoxify/actions/workflows/ci.yml/badge.svg)](https://github.com/SAMEERSHARMA2804/Stoxify/actions/workflows/ci.yml)

The GitHub Actions workflow installs the locked dependencies with `npm ci`, runs the TypeScript check (`npm run check`), and creates a production build (`npm run build`). Database-backed and authentication flows still require their configured services and environment variables for end-to-end verification.
