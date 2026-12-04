---
project: printIT
researched_at: 2026-11-22
recommended_platform: Cloudflare Workers
runner_up: Render
context_type: mvp
tech_stack:
  language: TypeScript
  framework: Astro 7 + React 19
  runtime: Cloudflare Workers (workerd) via @astrojs/cloudflare
---

## Recommendation

**Deploy on Cloudflare Workers.**

printIT is a small, stateless Astro 7 SSR catalog. Auth and data stay on Supabase. The app does not need a process that stays alive between requests, the audience is one region, and the cost target is the cheapest plan that still serves real pages. Cloudflare Workers is the only candidate that passed all five agent-facing checks, and the scaffold already uses `@astrojs/cloudflare` with `output: "server"`. At this traffic the bill is $0 only while each invocation stays inside the Free plan's 10 ms CPU cap. SSR plus the Supabase session check usually does not, so plan on the $5 Workers Paid minimum. That is still the cheapest fit that does not require swapping adapters.

## Platform Comparison

Scores use Pass / Partial / Fail against CLI maintenance, managed hosting, agent-readable docs, a scriptable deploy, and an MCP or first-class agent integration. Statuses were checked on 2026-11-22. Cost is a weight, not a sixth column: a shop catalog cannot use Vercel Hobby, and a new Fly.io organization has no free machines.

| Platform | CLI-first | Managed/Serverless | Agent-readable docs | Stable deploy API | MCP / Integration |
|---|---|---|---|---|---|
| Cloudflare Workers | Pass | Pass | Pass | Pass | Pass |
| Render | Partial | Pass | Pass | Partial | Pass |
| Netlify | Partial | Pass | Pass | Partial | Pass |
| Fly.io | Pass | Pass | Pass | Pass | Partial |
| Vercel | Pass | Pass | Pass | Partial | Partial |
| Railway | Partial | Pass | Pass | Partial | Partial |

Cloudflare Workers is a workerd isolate. `wrangler deploy`, `wrangler rollback`, and `wrangler tail` cover the loop. Docs ship as MDX plus `llms.txt`. The official MCP server has been generally available since 2026-09-26. `@astrojs/cloudflare` 14 deploys to Workers and no longer deploys to Pages. WebSockets exist, but this app does not need them. D1, KV, R2, and Queues are co-located and unused here because Supabase stays external.

Render runs Astro SSR as a Node web service after swapping in `@astrojs/node`. A first-party CLI can create deploys and tail logs. Rollback is the dashboard or `POST /v1/services/{id}/rollback`, not a CLI command. Docs include `llms.txt`. The MCP server had no beta label on 2026-11-22. A free web service still exists and spins down after 15 idle minutes. Always-on starts at $7 per month.

Netlify runs Astro 7 SSR through `@astrojs/netlify` as Node Functions. `netlify deploy --prod` and `netlify logs --follow` are CLI. Rollback is the UI or a restore API, and a later Git publish overwrites it. Docs include `llms.txt`. The official MCP server had no beta label on the page updated 2026-11-18. Accounts created since 2025-09-04 get 300 credits per month on the free plan, then sites pause. Each production deploy costs 15 credits.

Fly.io runs the site as a Node container on Linux Machines. `fly deploy`, `fly logs`, and an image rollback are CLI, and the docs include `llms.txt`. Hosted MCP was not labeled beta, but `fly mcp` subcommands were experimental on 2026-11-22. New organizations no longer get free machines. The first Astro deploy creates two Machines. The cheap path is a few dollars per month if one machine scales to zero, and more if both stay up. A card is required after the short trial.

Vercel runs Astro SSR on Node through `@astrojs/vercel`. The CLI deploys and rolls back. On Hobby, rollback only reaches the previous production deployment. Docs are markdown via `llms.txt`. The MCP server was still a public beta with no GA changelog as of 2026-11-22. Hobby is $0 and forbids commercial use. A priced print catalog is commercial, so the real plan is Pro at $20 per month.

Railway runs Astro through `@astrojs/node`. `railway up` and `railway logs` are CLI. Rollback is a dashboard action. `railway redeploy` only repeats the latest deploy. Docs include `llms.txt`. Hosted MCP was not labeled beta. Automations created through that MCP were in the Priority Boarding beta on 2026-11-22. The free plan allows about $1 of usage and then sleeps the service. A small always-on Node process lands on the $5 Hobby minimum. The published Astro guide still shows Astro 4 and `output: "hybrid"`.

### Shortlisted Platforms

#### 1. Cloudflare Workers (Recommended)

It won on the five checks and on cost once Vercel's commercial-use ban and Fly.io's machines are counted. The repo already has the Workers adapter, `wrangler.jsonc`, and `nodejs_compat`. Supabase stays a separate service. The open risk is the Free CPU cap, accepted with the $5 Paid plan as the mitigation.

#### 2. Render

It is the clearest $0 alternative. A free web service covers this traffic and the MCP is usable. The gap is an adapter swap to Node, a spin-down after 15 minutes, and no CLI rollback. That is a worse daily loop for an after-hours catalog that should open when a buyer arrives.

#### 3. Netlify

It has a current Astro 7 adapter and an official MCP server. The gap is credit accounting. Production deploys spend 15 credits each, and an empty balance pauses the site. Rollback is not one CLI command.

## Anti-Bias Cross-Check: Cloudflare Workers

### Devil's Advocate — Weaknesses

1. The Free plan allows 10 ms of CPU per invocation. Middleware calls Supabase on every request, and Cloudflare's own docs put typical SSR at 10–20 ms. Crossing the cap returns Error 1102. The realistic bill is the $5 Paid minimum, not zero.
2. `@astrojs/cloudflare` 14 does not deploy to Pages. `tech-stack.md` still names `cloudflare-pages`. A Pages project created from that note will not run this adapter.
3. The Worker build accepts only Node APIs covered by `nodejs_compat`. A dependency that imports an unsupported built-in fails `astro build` on workerd even when a local Node process is happy.
4. The Free plan allows 50 subrequests per invocation. One print card with a few Supabase calls fits. A page that queries many rows in one render can hit the cap.
5. `wrangler rollback` only reaches the latest 100 versions, and versions older than 30 days can be deleted. It does not undo Supabase writes.

### Pre-Mortem — How This Could Fail

The catalog launches on the Workers Free plan because `npm run dev` feels fast and no one is buying yet. Every request still runs the Supabase session check. After a few weeks of real pages, that check plus the print card sits over the 10 ms CPU allowance and some visitors get Error 1102. The stack note still says Cloudflare Pages, so the next attempt creates a Pages project and points Git at it. `@astrojs/cloudflare` 14 cannot deploy there, and the public URL serves a broken or static shell with no prices. The laptop is also below the Node 22.12 line in `.nvmrc`, so the workerd build error stays hidden until Cloudflare runs the build. The recovery is a $5 Workers plan and a Workers deploy, in the same week the catalog was supposed to be filled.

### Unknown Unknowns

- Static files, including a background video, do not count as Worker requests. Only the SSR invocation does.
- `wrangler.jsonc` already sets `nodejs_compat`. Its `compatibility_date` is `2026-05-08`, which is before the date when that flag turns on by default. The explicit flag is what keeps Node compatibility on. Do not delete it when refreshing the date.
- The current Astro deploy template also lists `global_fetch_strictly_public`. This repo's config does not. Fetch behavior can differ from a brand-new `astro add cloudflare` project until that flag is a deliberate choice.
- The adapter can provision a Workers KV namespace named `SESSION` on deploy, and KV writes can take up to 60 seconds to propagate. This app uses Supabase cookies, not `Astro.session`. Set `session: false` if that KV namespace is unwanted.
- The default image service on this adapter is `cloudflare-binding`, which provisions an Images binding at deploy. The catalog's pictures need a decision before the first production build: keep that binding, or set `imageService: "compile"`.
- Production secrets are Wrangler secrets. `.dev.vars` is local only.
- Live logs are unavailable for zones on the Cloudflare China network. That does not affect a single region outside China.

## Operational Story

- **Preview deploys**: `npm run dev` in `.bootstrap-scaffold` is the daily loop. On Astro 7 with `@astrojs/cloudflare` 14 it already runs workerd, so a separate `wrangler dev` is not the local path. `npm run build` then `npm run preview` checks the production bundle locally, also on workerd. `npx astro build && npx wrangler deploy` publishes the workers.dev URL. The existing GitHub Actions workflow lints and builds. It does not deploy, and it does not create a per-PR URL. Fork pull requests must not receive production secrets.
- **Secrets**: local values live in `.bootstrap-scaffold/.dev.vars` (`SUPABASE_URL`, `SUPABASE_KEY`), which stays gitignored. Production values are set with `npx wrangler secret put SUPABASE_URL` and `npx wrangler secret put SUPABASE_KEY`. `wrangler secret list` shows names, not values. Rotation is another `secret put` of the same name. Only people who can administer the Cloudflare account can read or replace them.
- **Rollback**: `npx wrangler rollback` or `npx wrangler rollback <VERSION_ID>` publishes an older Worker version at 100% traffic. It is limited to the latest 100 versions, and versions older than 30 days can disappear. Supabase rows and migrations stay as they are.
- **Approval**: a person logs in with `npx wrangler login`, attaches a custom domain, moves the account from Free to Paid, deletes the Worker, and rotates production secrets. After that login exists, an agent may build, deploy, tail logs, and roll back the Worker.
- **Logs**: `npx wrangler tail` streams runtime logs. `observability.enabled` is already true in `wrangler.jsonc`. Build failures show up in the `astro build` output before deploy.

## Risk Register

| Risk | Source | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| SSR plus the Supabase session check exceeds the Free 10 ms CPU cap and returns Error 1102 | Devil's advocate | H | M | Treat Workers Paid ($5/month) as the plan if 1102 appears. Confirm with `npx wrangler tail` before sharing the URL. |
| A deploy is aimed at Pages because `tech-stack.md` says `cloudflare-pages` | Devil's advocate | H | H | Deploy only with `npx wrangler deploy`. Do not create a Pages project for this adapter. |
| A dependency imports a Node API that workerd rejects | Devil's advocate | M | H | Keep `nodejs_compat`. Run `npm run build` on Node 22.14.0 and replace any import the Worker build cannot resolve. |
| One SSR page makes more than 50 subrequests on the Free plan | Devil's advocate | L | M | Keep each catalog render to a few Supabase calls. |
| `wrangler rollback` cannot reach an old version, and it never reverts Supabase data | Devil's advocate | L | M | Roll back soon after a bad deploy. Treat database changes as one-way unless a migration says otherwise. |
| The site stays on Free until errors start, then gets moved to Pages | Pre-mortem | M | H | If 1102 shows up, upgrade the Workers plan. Leave the adapter on Workers. |
| `global_fetch_strictly_public` is absent, unlike a new Astro 7 Cloudflare config | Unknown unknowns | L | M | Compare `wrangler.jsonc` with the current Astro Cloudflare deploy guide before changing fetch behavior. |
| Deploy provisions a `SESSION` KV namespace the app does not use | Unknown unknowns | M | L | Set `session: false` in the Astro config if `Astro.session` is unused. |
| Production starts without Wrangler secrets because `.dev.vars` worked locally | Unknown unknowns | H | H | Run `npx wrangler secret put` for `SUPABASE_URL` and `SUPABASE_KEY`. Do not commit `.dev.vars`. |
| Live logs are unavailable on the Cloudflare China network | Research finding | L | L | Ignore unless a zone is on that network. |

## Getting Started

The runnable app is in `.bootstrap-scaffold/`, not the repository root. Commands below assume that directory. Versions in the tree are Astro `^7.3.2`, `@astrojs/cloudflare` `^14.3.1`, and Wrangler `^4.131.1`. Node is `22.14.0` in `.nvmrc`. Astro 7's build requires Node `>=22.12.0`.

1. Use Node 22.14.0, then `npm run dev` for the daily loop. That dev server already uses workerd. Check a production bundle with `npm run build` and `npm run preview`, not `wrangler dev`.
2. In `wrangler.jsonc`, change `name` from `10x-astro-starter` to `print-it` before the first deploy. Leave `main` as `@astrojs/cloudflare/entrypoints/server`, keep `nodejs_compat`, and keep `assets.directory` as `./dist`.
3. Run `npx wrangler login`.
4. Run `npx wrangler secret put SUPABASE_URL` and `npx wrangler secret put SUPABASE_KEY`.
5. Run `npx astro build && npx wrangler deploy`. Wrangler prints the workers.dev URL.

## Out of Scope

The following were not evaluated in this research:

- Docker image configuration
- CI/CD pipeline setup
- Production-scale architecture (multi-region, HA, DR)
