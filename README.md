# Planify

Planify is a mobile-first personal planning and wellness dashboard built with React and TypeScript. It combines work, study, training, nutrition, sleep, water, mood, habits, and AI-assisted coaching in a single multilingual interface.

The application supports:

- A local demo mode with browser-based data
- Supabase authentication and database integration
- An optional Express and SQLite API for local development
- English, French, Arabic, and Moroccan Darija
- Light, dark, and system themes

## Features

- Landing page and onboarding
- Sign up, login, password recovery, email verification, and protected routes
- Dashboard with wellness metrics and daily challenges
- Food scanning and meal tracking
- AI coach chat
- Training, gym, work, study, routine, calendar, and analytics areas
- Sleep, water, steps, mood, and relaxation trackers
- Notifications and reminder settings
- Awards and achievement progression
- User profile, plans, and application settings

## Technology stack

- React 18
- TypeScript
- Vite 5
- React Router 6
- Zustand
- Tailwind CSS
- Framer Motion
- Recharts
- Supabase
- Express 5
- SQLite through `better-sqlite3`

## Prerequisites

- Node.js 18 or 20 is recommended
- npm
- Supabase account for hosted authentication and database features

Node.js 18 or 20 provides the most reliable compatibility for the native SQLite dependency used by the optional API.

## Installation

```bash
npm install
copy .env.example .env
```

On macOS or Linux:

```bash
cp .env.example .env
```

Never commit a populated `.env` file or expose server secrets in `VITE_*` variables.

## Run locally

Start only the Vite frontend:

```bash
npm run dev
```

Open http://localhost:5173.

Start the frontend and optional Express API together:

```bash
npm run dev:all
```

The services run at:

| Service | URL |
|---------|-----|
| Web application | http://localhost:5173 |
| Express API | http://localhost:8787 |
| API health check | http://localhost:8787/api/health |

The Vite server proxies `/api` requests to the Express server.

## Authentication modes

Planify checks for Supabase configuration first. If Supabase is not configured, it can use the local demo or legacy Express API flow.

### Local demo mode

Leave Supabase variables empty and set:

```dotenv
VITE_USE_REAL_API=false
```

Authentication and demo data are stored in the browser.

### Supabase mode

Configure these public variables:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
NEXT_PUBLIC_SITE_URL=http://localhost:5173
```

Vite-style names are also supported:

```dotenv
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_SITE_URL=http://localhost:5173
```

Run the SQL migrations from `supabase/migrations/` in the Supabase SQL Editor and configure the redirect URLs described in [SUPABASE_SETUP.md](SUPABASE_SETUP.md).

### Legacy Express API mode

Configure:

```dotenv
VITE_USE_REAL_API=true
VITE_API_BASE_URL=
JWT_SECRET=replace-with-a-long-random-secret
CORS_ORIGIN=http://localhost:5173
SERVER_PORT=8787
DATABASE_PATH=./server/data/planify.db
DEV_LOG_EMAILS=true
```

Then start the API:

```bash
npm run dev:server
```

The API uses bcrypt, JWT cookies, SQLite, rate limiting, Helmet, Zod validation, and CORS credentials. See [server/README.md](server/README.md) for endpoints.

## Environment variables

| Variable | Purpose |
|----------|---------|
| `NEXT_PUBLIC_SUPABASE_URL` / `VITE_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` / `VITE_SUPABASE_ANON_KEY` | Supabase browser-safe anon key |
| `NEXT_PUBLIC_SITE_URL` / `VITE_SITE_URL` | Public app URL used for auth redirects |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only Supabase key |
| `VITE_USE_REAL_API` | Enables the legacy Express API |
| `VITE_API_BASE_URL` | Remote Express API URL; leave empty for same-origin/proxy |
| `VITE_APP_NAME` | Optional public application name |
| `SERVER_PORT` | Express API port |
| `JWT_SECRET` | Secret used to sign legacy API JWT cookies |
| `JWT_EXPIRES_IN` | Legacy JWT lifetime |
| `CORS_ORIGIN` | Origin allowed to call the Express API |
| `DATABASE_PATH` | SQLite database location |
| `DEV_LOG_EMAILS` | Logs development verification and reset links |
| `RESEND_API_KEY` | Optional server-side Resend integration |
| `FROM_EMAIL` | Optional sender address |

## Available scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the Vite frontend |
| `npm run dev:server` | Start the Express API in watch mode |
| `npm run dev:all` | Start frontend and API together |
| `npm run build` | Type-check and create the production frontend build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run the TypeScript application type-check |
| `npm run start:server` | Start the Express API without watch mode |

## Project structure

```text
src/
  components/     Shared UI, layout, auth, navigation, and feature components
  config/         Navigation and plan configuration
  hooks/          Reusable React hooks
  i18n/           Locale messages
  lib/            Supabase, environment, API, localization, and utility helpers
  pages/          Route-level application pages
  services/       Application and integration service layers
  store/          Zustand stores
  types/          Shared TypeScript types

server/
  src/
    db/           SQLite initialization
    routes/       Authentication and notification routes
    services/     Server notification logic
    middleware/   Express middleware
  data/           Local SQLite database files

supabase/
  migrations/     Database schema and profile setup
```

## Main application routes

| Route | Area |
|-------|------|
| `/` | Landing page |
| `/signup` | Account creation |
| `/login` | Sign in |
| `/forgot-password` | Password recovery |
| `/auth/callback` | Supabase auth callback |
| `/reset-password` | New-password form |
| `/app` | Main dashboard |
| `/app/chat` | AI coach |
| `/app/food-scan` | Food scanner |
| `/app/training` | Training |
| `/app/gym` | Gym |
| `/app/sleep` | Sleep tracking |
| `/app/water` | Water tracking |
| `/app/steps` | Step tracking |
| `/app/mood` | Mood tracking |
| `/app/relax` | Relaxation |
| `/app/work` | Work planning |
| `/app/study` | Study planning |
| `/app/routine` | Routines |
| `/app/calendar` | Calendar |
| `/app/analytics` | Analytics |
| `/app/notifications` | Notification inbox |
| `/app/awards` | Awards |
| `/app/profile` | Profile |
| `/app/settings` | Settings |

## Build and preview

```bash
npm run build
npm run preview
```

The static production output is written to `dist/`.

## Deploy to Vercel

Planify is a Vite single-page application.

Use these Vercel settings:

| Setting | Value |
|---------|-------|
| Framework preset | Vite |
| Build command | `npm run build` |
| Output directory | `dist` |
| Install command | `npm install --ignore-scripts` |

For demo-only hosting, set:

```dotenv
VITE_USE_REAL_API=false
```

For Supabase hosting, add:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
NEXT_PUBLIC_SITE_URL=https://your-production-domain.com
```

The Express and SQLite server is not a serverless Vercel deployment target. To use it in production, deploy `server/` to a Node-compatible host and set `VITE_API_BASE_URL` to that API's public URL.

Full deployment instructions are available in [DEPLOY.md](DEPLOY.md), and Supabase setup is covered in [SUPABASE_SETUP.md](SUPABASE_SETUP.md).

## Production notes

- The SQLite API is intended for local development or a persistent Node host; it is not suitable for Vercel's ephemeral filesystem.
- Supabase is the recommended production authentication and database provider.
- AI coaching and food scanning currently use mock/service implementations until external AI providers are configured.
- Verification emails in local development are logged when `DEV_LOG_EMAILS=true`; configure Resend or SMTP for production delivery.
- Use HTTPS and strong secret values for production deployments.
