# Hosting and deploys

The site (website + game) is served by **Cloudflare Pages**, project `kthpokersociety`, connected to GitHub `lovedenkillenja/kthpokersociety`. No build step: build command empty, output directory `/` (repo root). Supabase (databases, Edge Functions) is deployed separately, see `docs/DATABASE.md`.

## How a change goes live
1. Work on a branch `work/<topic>`, push it. Cloudflare builds a preview at `https://work-<topic>.kthpokersociety.pages.dev` (slashes become dashes).
2. Check the preview (checklist below for anything touching `functions/`, `shared/` or `_headers`).
3. Merge to `main` (fast-forward or merge commit, never force-push) and push. Cloudflare deploys `main` to kthpokersociety.se within about a minute.
4. Delete the work branch.

**Transition (until Love has done "Production branch" below):** production still deploys from `work/cloudflare`. Push live changes as `git push origin main main:work/cloudflare`.

## Production branch (Love, one-time)
Cloudflare dashboard → **Workers & Pages** → `kthpokersociety` → **Settings** → **Builds & deployments** (in some dashboards **Build** → **Branch control**) → **Production branch** → set to `main` → Save. Then deploy once: **Deployments** → latest `main` deployment → **Retry deployment** (or push any commit to `main`). Check kthpokersociety.se, then the agent deletes the branch `work/cloudflare`.

## Cloudflare settings that matter
- **Secrets** (Settings → Variables and Secrets, Production and Preview, type Secret): `DEV_CODE` (game developer code) and `DEV_COOKIE_SECRET` (long random string). Missing either: the game gate stays closed for everyone (403). Never put the values in git, docs or chat. Secrets only apply to new deployments.
- **Functions quota (free plan):** the middleware runs on every request (10 to 30 per page load), so the daily free quota is roughly 3,000 to 10,000 page views and resets at midnight UTC. Settings → Runtime sets what happens when it runs out: fail closed (whole site shows an error until reset; recommended while the game is gated) or fail open (gate and block list off). Which one is set now is UNVERIFIED: check the setting. The paid Workers plan removes the limit. Do not add a `_routes.json` exclude to save quota: encoded paths could then skip the middleware.
- **DNS:** the zone `kthpokersociety.se` is on Cloudflare (nameservers set at Loopia, the registrar). Custom domains `kthpokersociety.se` and `www.kthpokersociety.se` are attached to the Pages project. DNS or domain changes: ask Love first.
- **Unknown paths** return `index.html` with status 200 (Pages single-page fallback, there is no `404.html`).

## What the middleware does (`functions/_middleware.js`)
1. `/game` and `/game/*`: developer-code gate (`shared/game-gate-core.js`). Without a valid `kps_dev` cookie (HMAC, 30 days, Path=/game) the visitor gets "Game coming soon" with a code field (401). Missing secrets: 403, no form.
2. Repository files (`BLOCKED` in `shared/site-policy.js`: docs, supabase, functions, shared, agent files, tests, scripts) answer 404, also for encoded, doubled-slash, dot-segment and upper-case variants.
3. Adds the security headers (`SECURITY_HEADERS`, identical to `_headers`; CSP allows only jsDelivr supabase-js 2.45.4, Google Fonts and the two Supabase projects). Changing the supabase-js version means updating the CSP in both places and the SRI hashes in `index.html` and `game/index.html`.

**Launching the game:** remove the `isGamePath` branch in the middleware and add `/game/dev/*` to `BLOCKED`. `shared/game-gate-core.js` and `game/tests/game-gate.test.js` can then go.

## Checklist after changing the middleware, `shared/` or `_headers`
Run against the branch preview (`B=https://<branch>.kthpokersociety.pages.dev`). Never paste the dev code into a shared log.
- [ ] `curl -sI $B/` → 200, and `content-security-policy`, `x-frame-options: DENY`, `permissions-policy`, `referrer-policy`, `x-content-type-options` each exactly once.
- [ ] `/docs/PROJECT.md`, `/%64ocs/PROJECT.md`, `/supabase/`, `/functions/_middleware.js`, `/shared/site-policy.js`, `/AGENTS.md`, `/_headers` → 404.
- [ ] `curl -sI $B/game/` → 401 with `x-robots-tag: noindex` and `cache-control: no-store`; in a browser the code form shows. Right code → 303 to `/game/` and cookie `kps_dev`; lobby loads and login works (no CSP errors in the console). With the cookie, `/game/tests/engine.test.js` is still 404.
- [ ] Home page and game at 375px and desktop width, no console errors.

`node --test` already covers header parity, the block list and the gate logic locally; `wrangler pages dev .` runs the middleware locally (needs a `.dev.vars` file with throwaway values, git-ignored).

## Netlify (retired 2026-12-05)
The site ran on Netlify until mid-November 2026. Netlify config was removed from the repo on 2026-12-05. Three Netlify projects remain and should be deleted by Love: `kthpokersociety` (prototype 1), `kthpokersociety-prototype-2` and `kthpokersociety-v3` (the merged site, id `fc4c2884-6e35-405b-86fb-319b463b6ff8`). In Netlify: open the project → **Project configuration** → **General** → **Danger zone** → **Delete this project**. Before deleting `kthpokersociety-v3`, check under **Domain management** that `kthpokersociety.se` is not listed there as in use, or remove it from the list (it has no effect on DNS, which is at Cloudflare). There is no way back to Netlify after the config removal other than restoring it from git history (commit before the cleanup is in `docs/history/branches.md`).
