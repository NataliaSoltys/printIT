# Repository Guidelines

printIT is a small public print catalog with admin login. The runnable app is this repository root: Astro 7 SSR, React 19, TypeScript, Tailwind 4, Supabase, and Cloudflare Workers. Product intent is `@context/foundation/prd.md`. The stack decision is `@context/foundation/tech-stack.md`. The deploy decision is `@context/foundation/infrastructure.md`, and the first-deploy checklist is `@context/changes/deployment/deployment-plan.md`.

## Hard rules

Run npm scripts from the repository root.

Do not write under `context/archive/`.

Use Node `22.14.0` (`@.nvmrc`). `astro@7` requires `>=22.12.0`.

Deploy with `npx wrangler deploy` to the Worker named `print-it`. Do not create a Cloudflare Pages project. `@astrojs/cloudflare` 14 does not publish there.

Keep `SUPABASE_URL` and `SUPABASE_KEY` out of git. Copy `@.env.example` to `.env` or `.dev.vars`. Do not commit either file. Production values are Wrangler secrets (`npx wrangler secret put`), not `.dev.vars`.

`session` is `false` in `@astro.config.mjs`. Auth cookies come from Supabase. Do not add an Astro session KV binding. The image service is `compile` until a page renders `<Image>` on demand.

Leave `nodejs_compat` in `@wrangler.jsonc`. Do not delete it when touching `compatibility_date`. Do not add `global_fetch_strictly_public` unless that fetch change is intentional.

Root `@CLAUDE.md` is the lesson router, not the app.

## Commands

- `npm run dev` — Cloudflare workerd dev server.
- `npm run lint` — ESLint. `npm run lint:fix` applies fixes. `npm run format` runs Prettier.
- `npm run build` — production SSR build. `SUPABASE_URL` and `SUPABASE_KEY` are optional at build time and required at runtime.
- `npm run preview` — serve that build on workerd. This is the local production check, not `wrangler dev`.
- `npm run smoke` — auth flow in `@scripts/smoke.mjs` against a running server. `BASE_URL` defaults to `http://localhost:4321`.
- `npx astro build && npx wrangler deploy` — publish the workers.dev URL after `npx wrangler login` and the two secrets.

Husky plus `lint-staged` in `@package.json` runs `eslint --fix` on `*.{ts,tsx,astro}` and `prettier --write` on `*.{json,css,md}`.

## Where code and docs live

- `src/pages/` — pages and `api/` routes. `output` is `"server"` in `@astro.config.mjs`.
- `src/middleware.ts` — session on every request. `PROTECTED_ROUTES` is `["/dashboard"]`; other paths stay public.
- `src/components/` — Astro chrome and React auth islands. shadcn UI is under `ui/`. Merge classes with `cn()` from `@/lib/utils`.
- `src/lib/` — Supabase client and helpers. `@/*` maps to `./src/*` in `@tsconfig.json`.
- `context/foundation/` — `prd.md`, `tech-stack.md`, `infrastructure.md`, `shape-notes.md`. `context/changes/` — one folder per in-flight change.
- Catalog pages from the PRD are absent. `src/pages/` is still `index`, `auth/*`, and `dashboard`.

## CI and deploy

`@.github/workflows/ci.yml` triggers on push and pull request to `main`: `npm ci`, `npx astro sync`, `npm run lint`, `npx astro check`, `npm run build` (secrets `SUPABASE_URL`, `SUPABASE_KEY`), then a smoke job on local Supabase. That workflow does not deploy.

Pushes to `main` publish through Cloudflare Workers Builds (build `npm run build`, deploy `npx wrangler deploy`). Rollback is `npx wrangler rollback` and does not revert Supabase data.

Root commits are one capitalized sentence and no type prefix. Match that. Remote: `https://github.com/NataliaSoltys/printIT.git`, branch `main`.
