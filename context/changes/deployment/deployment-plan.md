# printIT — pierwsze wdrożenie na Cloudflare Workers

Host: Cloudflare Workers (`@astrojs/cloudflare` 14, `npx wrangler deploy`).
Aplikacja: Astro 7 + React 19 + TypeScript + Tailwind 4. Auth i dane: Supabase.
GitHub Actions: lint, `astro check`, build, smoke. Publikacja z `main`: Cloudflare Workers Builds.

Nie tworzyć projektu Cloudflare Pages. Adapter 14 tam nie publikuje.

## Faza 0 — zanim da się opublikować

- [x] Node.js 22 (`node -v` = v22.23.5, pakiet `OpenJS.NodeJS.22`). Astro 7 wymaga `>=22.12.0`. `.nvmrc` zostaje przy 22.14.0.
- [x] Konto Cloudflare i `npx wrangler login` w korzeniu repo (nataliasoltys00@gmail.com).
- [ ] Hostowany projekt Supabase. `SUPABASE_URL` = `https://<ref>.supabase.co`, `SUPABASE_KEY` = klucz anon. Adres `127.0.0.1` z lokalnego Dockera nie działa z Workera.
- [ ] Sekrety wklejone lokalnie: `npx wrangler secret put SUPABASE_URL` i `npx wrangler secret put SUPABASE_KEY`. `wrangler secret list` jest puste — na koncie nie było lokalnych wartości Supabase. Nie commitować `.dev.vars` ani `.env`.
- [ ] Supabase → Authentication → URL Configuration: Site URL = `https://print-it.natalia-printit.workers.dev`.

Workers Paid ($5/mies.) wchodzi dopiero, gdy `npx wrangler tail` pokaże Error 1102. Własna domena jest poza tym wdrożeniem.

## Faza 1 — aplikacja w korzeniu

- [x] Zawartość `.bootstrap-scaffold/` jest w korzeniu `printIT`.
- [x] Zagnieżdżony `.git` startera (`przeprogramowani/10x-astro-starter`) usunięty. Remote zostaje `NataliaSoltys/printIT`.
- [x] Poza gitem: `node_modules/`, `.env`, `.dev.vars`, `dist/`, `.wrangler/`.

## Faza 2 — config przed pierwszym buildem

- [x] `wrangler.jsonc`: `name` = `print-it`.
- [x] Zostawione: `main` = `@astrojs/cloudflare/entrypoints/server`, `assets.directory` = `./dist`, `compatibility_flags` = `nodejs_compat`, `compatibility_date` = `2026-05-08`.
- [x] Bez `global_fetch_strictly_public`.
- [x] `astro.config.mjs`: `session: false` (sesja jest w ciasteczkach Supabase, nie w `Astro.session`).
- [x] `adapter: cloudflare({ imageService: "compile" })` — brak `<Image />` w `src/`. Binding Images wraca, gdy katalog dostanie zdjęcia na stronach SSR.
- [x] `.github/workflows/ci.yml` odpala się na `main`, bez joba deploy.

## Faza 3 — pierwszy adres

W korzeniu, po loginie i sekretach:

```bash
npx astro build && npx wrangler deploy
```

- [x] Wrangler wypisał URL `https://print-it.natalia-printit.workers.dev`. Subdomena konta: `natalia-printit`.
- [ ] `npx wrangler secret list` pokazuje `SUPABASE_URL` i `SUPABASE_KEY` (same nazwy). Na razie lista jest pusta, więc baner mówi, że Supabase nie jest skonfigurowany.
- [x] Strona główna i `/auth/signin` odpowiadają HTTP 200 (po IPv4; lokalny IPv6 dostaje błąd TLS).
- [x] `npx wrangler tail` przy odświeżeniu tych ścieżek pokazał `Ok`, bez Error 1102.

Lokalny sprawdzian przed publikacją: `npm run build` i `npm run preview` (workerd). Osobny `wrangler dev` nie jest ścieżką tego projektu.

## Faza 4 — kolejne wdrożenia z `main`

Robi to Workers Builds, nie GitHub Actions.

- [ ] W Settings → Builds kliknąć **GitHub** (przycisk jest na otwartej stronie) i wybrać `NataliaSoltys/printIT`. Token z `wrangler login` dostaje 403 na Workers Builds API, więc to połączenie jest tylko w dashboardzie.
- [ ] Gałąź produkcyjna: `main`. Build: `npm run build`. Deploy: `npx wrangler deploy`. Zmienna builda: `NODE_VERSION=22.14.0`.
- [x] Nazwa workera w dashboardzie = `print-it` (jak `name` w `wrangler.jsonc`).
- [ ] Build używa Node zgodnego z `.nvmrc` (22.14.0).
- [ ] Po połączeniu Builds push na `main` publikuje produkcję. Kod jest już na `main` (`267dd64`). Rollback: `npx wrangler rollback` (nie cofa danych Supabase). GitHub Actions nie ma joba deploy.

## Poza zakresem

Własna domena, upgrade na Paid zanim pojawi się 1102, Docker, job deploy w GitHub Actions, projekt Cloudflare Pages.
