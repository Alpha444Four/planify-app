# Deploy Planify to Vercel

This guide configures Vercel deployments. The public demo is currently hosted
on GitHub Pages, so Vercel environment variables do not affect that site. For
GitHub Pages, provide `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, and
`VITE_SITE_URL` at build time, then rebuild and redeploy the static site. Never
commit these values in a populated `.env` file.

## Why builds fail with `TS18003: No inputs were found`

Your GitHub repo must include the **`src/`** folder (all `.tsx` / `.ts` app code).  
If only `package.json`, `index.html`, and tsconfig are pushed, Vercel has nothing to compile.

Check: https://github.com/Alpha444Four/PlanifyApp — you should see a **`src`** directory.

## Push the full project (run from this folder)

```bash
git add src public server vercel.json .env.example package.json package-lock.json vite.config.ts tsconfig.json tsconfig.app.json tsconfig.node.json index.html postcss.config.js tailwind.config.js README.md .gitignore
git status
git commit -m "Add app source and Vercel config for deployment"
git push origin main
```

**Do not commit `.env`** (secrets). If `.env` is already on GitHub, remove it:

```bash
git rm --cached .env
echo .env>>.gitignore
git commit -m "Stop tracking .env"
git push origin main
```

Then rotate `JWT_SECRET` and any API keys.

## Vercel settings

| Setting | Value |
|---------|--------|
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install --ignore-scripts` |

## Environment variables (Vercel dashboard)

Add these in **Project → Settings → Environment Variables**. Apply the Supabase
and site URL values to **Production** and **Preview**, then redeploy.

| Variable | Value |
|----------|--------|
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon/publishable key (client-visible) |
| `VITE_SITE_URL` | The deployed Vercel site URL, without a trailing slash |
| `VITE_USE_REAL_API` | `false` (Supabase auth is used when configured) |
| `VITE_API_BASE_URL` | *(empty)* |
| `VITE_APP_NAME` | `Planify` |

Never put the Supabase `service_role` key in a `VITE_*` or `NEXT_PUBLIC_*`
variable; those values are embedded in the public browser bundle. Configure
Supabase **Authentication → URL Configuration** with the Vercel site URL and
its `/auth/callback` and `/reset-password` redirect URLs. See
[SUPABASE_SETUP.md](SUPABASE_SETUP.md) for the database migration and provider
setup.

## Verify before push

```bash
npm install
npm run build
```
