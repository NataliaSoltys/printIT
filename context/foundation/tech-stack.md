---
starter_id: 10x-astro-starter
package_manager: npm
project_name: print-it
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-workers
  ci_provider: github-actions
  ci_default_flow: auto-deploy-on-merge
  bootstrapper_confidence: first-class
  path_taken: standard
  quality_override: false
  self_check_answers: null
  has_auth: true
  has_payments: false
  has_realtime: false
  has_ai: false
  has_background_jobs: false
---

## Why this stack

printIT is a small, after-hours web catalog with admin login and no payments. The user chose the recommended JS web starter: Astro + React 19 + TypeScript + Tailwind CSS 4 + Supabase + Cloudflare. That covers public pages, API routes, typed contracts, admin auth, and file storage without a shopping cart. Solo + 5-week timeline favors a batteries-included, convention-heavy stack. Cloudflare Workers is the deploy target via `@astrojs/cloudflare` and `wrangler deploy`. GitHub Actions lints and builds; Cloudflare Workers Builds auto-deploys on merge to main. Scaffolding is first-class (registered CLI, not end-to-end battle-tested).
