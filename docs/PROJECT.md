# KTH Poker Society: project overview

Last updated: 2026-12-05 (after the cleanup). Update sections 4 and 5 at the end of every work session. Keep this file short: details go in the topic docs listed in section 6, history in `docs/history/`.

## 1. What this is
KTH Poker Society is a student association at KTH Royal Institute of Technology (Stockholm) for poker strategy, probability and game theory. **Play money only, never real money.** The project has three parts:

1. **Website** (`index.html`): presents the society, member sign-up/login (KTH email only), team roles (applications currently closed).
2. **Member accounts** (Supabase Auth + table `members`), copied to a private Google Sheet.
3. **Play-money Texas Hold'em** (`game/`, plus practice mode against bots at `/game/practice/`). Finished and tested, **not public yet**: `/game` is behind a server-side developer code.

People: **Love** (co-founder, owner) decides. He writes Swedish; answer him in Swedish, short. All code, comments, commit messages, docs and agent prompts are in English. Agent roles: `AGENTS.md`.

## 2. Where everything is

| Thing | Where | Notes |
|---|---|---|
| Source code | GitHub `lovedenkillenja/kthpokersociety` (public) | **One branch: `main`.** Feature work on short-lived `work/<topic>` branches, merged and deleted |
| Live site | https://kthpokersociety.se (+ `www`) | Cloudflare Pages project `kthpokersociety`, auto-deploys on push to the production branch. Details: `docs/HOSTING.md` |
| Previews | `https://<branch>.kthpokersociety.pages.dev` | Every pushed branch gets one (slashes become dashes) |
| DNS | Cloudflare (nameservers set at Loopia, the registrar) | Changing DNS or domains: ask Love first |
| Members + game database | Supabase `tibyyjnghhwwcxvlwmiq` "KTH Poker Society – Members & Game" (eu-west-3) | Auth, `members`, chips, tables, hands, referrals. Edge Functions `table`, `act`, `welcome` |
| Applications database | Supabase `hrdqlaurdzyueviplbmj` "KTH Poker Society – Applications" (eu-north-1) | `board_applications` + private storage bucket `applicant-cvs`. Edge Function `apply` |
| Mail | Resend (`onboarding@resend.dev`) | Notices to the society inbox only (new application, new member). See `docs/DATABASE.md` |
| Google Sheet | Private sheet with tabs Applications and Members, fed by Apps Script | `docs/APPLICATIONS_SHEET.md` |
| Society inbox | kthpokersociety@gmail.com | |
| Spare domain | `kthpokersociety.online` | Unused. Ask Love before touching |
| Being retired | Netlify (3 projects) | Not used since Cloudflare. Love deletes them (`docs/HOSTING.md`, "Netlify") |

Public values (fine in code): the two Supabase URLs and their publishable (anon) keys. **Everything else is a secret** (service role keys, Resend key, sheet webhook token, `DEV_CODE`, `DEV_COOKIE_SECRET`): never in git, docs, logs or chat. Secrets live in Supabase Edge Function secrets, Cloudflare Pages secrets and on Love's computer.

## 3. Architecture in one screen
- **No build step anywhere.** Plain HTML/CSS/ES modules. Cloudflare serves the repo root as is.
- **`functions/_middleware.js`** (Cloudflare Pages Function) runs before every request: game gate on `/game*` (`shared/game-gate-core.js`), 404 for repo files (`shared/site-policy.js` `BLOCKED`), security headers incl. CSP. `_headers` holds the same headers (a test keeps them identical).
- **Website** (`index.html`, ~85 KB, CSS and JS inline; board photos in `assets/board/`): desktop (>= 961px) shows one "page" at a time via hash routing on `data-page`; mobile shows one long page. supabase-js v2.45.4 from jsDelivr, pinned with SRI and in the CSP. Details: `docs/WEBSITE.md`.
- **Accounts:** sign-up needs an `@kth.se` address and a numeric email code (enforced by database triggers too). Trigger on `auth.users` creates `members` + 1000 welcome chips. After login the site calls `welcome` once per session (notice mail + sheet copy).
- **Applications:** form → Edge Function `apply` (honeypot, rate limit, PDF CV to bucket) → `board_applications`, notice mail, sheet row. **Closed since 2026-12-05**: the section `#apply` is `hidden` in `index.html`; the function still runs.
- **Game:** the server decides everything. Edge Functions `table` and `act` run the pure engine (`game/engine/`, copied to `supabase/functions/_shared/engine/` by `game/scripts/sync-engine.js`; a test checks they match) and persist through SQL functions. Browsers only read (RLS) and never write chips; chips are an append-only ledger (`chip_ledger`). Rules and data model: `docs/poker/SPEC.md`.
- **Tests:** `node --test` from the repo root (about 260 tests: engine, game UI helpers, Edge Function handlers, middleware, gate, apply, sheets).

## 4. Current state (2026-12-05)
- Site live for everyone, still `noindex`. 58 member accounts (47 with a KTH address; 11 older non-KTH accounts are grandfathered). 7 applications received (16 Nov to 4 Dec); applications closed on 5 Dec.
- Game complete (milestones M1 to M7.1, wave 2 table redesign, wave 3 chips/sound/animation, practice mode) but gated.
- Edge Functions deployed: `table` v9 and `act` v9 (14 Nov), `welcome` v9 (16 Nov), `apply` v13 (16 Nov).
- All migrations in `supabase/migrations/` are applied (see `docs/DATABASE.md` for which project each belongs to).
- Cleanup 2026-12-05: Netlify config removed from the repo, prototype-era docs removed, live branch is `main`. The Mac folder `~/Downloads/kth-poker-workspace` is a clean clone on `main` (pull before working there).

## 5. Open issues (highest priority first)
0. **Love: delete the 13 old branches on GitHub** (list and reasons in `docs/history/branches.md`; agents in Claude Code sessions cannot delete branches through the GitHub proxy). github.com/lovedenkillenja/kthpokersociety → Branches → trash icon on each. Keep `main` and `work/cloudflare`.
1. **Love: switch Cloudflare's production branch to `main`** (`docs/HOSTING.md`, "Production branch"). Until then the live site deploys from `work/cloudflare`, which is kept equal to `main`: push with `git push origin main main:work/cloudflare`. Afterwards delete `work/cloudflare` and drop that habit.
2. **Love: delete the three Netlify projects** (`kthpokersociety`, `kthpokersociety-prototype-2`, `kthpokersociety-v3`). The old `kthpokersociety-v3` deploy still has the game behind its own gate; deleting it removes an unmaintained copy of the site.
3. **Delete applications by early February 2027.** The privacy notice promises deletion within two months after recruitment closes (closed 2026-12-05) unless the person is accepted. Love decides who was accepted; then delete the other rows, their CV objects in `applicant-cvs` and their sheet rows. Also delete the leftover test CV object `c6932222-9e7d-4b9d-b0f4-bdd037e55a20.pdf` and the "ZZ Upload Test" sheet row.
4. **`apply` CORS allow-list** (`supabase/functions/apply/handler.js`) still lists Netlify origins and not `*.kthpokersociety.pages.dev`. Fix together with the next change to `apply` (needs a function deploy). Not urgent while applications are closed.
5. **Wave 2 server fixes, deploy status UNVERIFIED.** The repo's `table`/`act` fold a seat that times out into sit-out and label timed-out checks as `check`. The functions were deployed on 14 Nov 17:40, after those fixes were written, so they are probably live; confirm by a two-account test (let one seat time out twice).
6. **Game launch checklist:** remove the `isGamePath` branch in `functions/_middleware.js` and add `/game/dev/*` to `BLOCKED`; two-account test (full hand, Realtime, Micro table); decide referral payout delay (now immediate, farmable; `referral_config()`); leaderboard and wallet ignore chips at tables (`get_leaderboard`); turn timers only advance while a client is connected and idle tables never close (needs `pg_cron`); client polls `table` every 3.5 s on top of Realtime (slow to 10–15 s once Realtime is verified); zero-chip proposal `claim_rescue_chips()` awaits Love's decision; menu link instead of "Game soon".
7. **Mail:** verify `kthpokersociety.se` at Resend, then switch `MAIL_FROM_ADDRESS`, turn on `WELCOME_MEMBER_MAIL`, and call `welcome` from `game/ui/auth-dialog.js` too.
8. **`noindex`** in `index.html`: remove when Love wants the site in Google. Also: `404.html`, `og:image`, WebP board photos, replace `'unsafe-inline'` in `script-src`.
9. **Applications database can pause** (free plan, rarely used now that applications are closed). Restore from the dashboard if needed before reopening applications.
10. **Database hygiene (low risk):** `anon`/`authenticated` have broader table privileges than needed on `members`, `chip_balances`, `public_hands` and `board_applications` (RLS blocks misuse today); leaked-password protection is off (Love's call).
11. **Content:** Adam Kango has initials instead of a photo; no event dates yet (Events section is an empty state).
12. **Tests:** 2 tests in `game/tests/apply-sheet.test.js` are reported as cancelled (timer-based "poster: times out" and the one after it); this predates the cleanup. Investigate.
13. **Decisions for Love, no deadline:** GitHub repo public or private; what to do with `kthpokersociety.online`; whether the 11 non-KTH accounts stay.

## 6. Where to read more
| Topic | File |
|---|---|
| Agent rules, roles, definition of done | `AGENTS.md` |
| Hosting, deploys, Cloudflare settings, retiring Netlify | `docs/HOSTING.md` |
| Website structure and behaviour | `docs/WEBSITE.md` |
| Databases, data access, migrations per project, mail | `docs/DATABASE.md`, `supabase/schema/` |
| Google Sheet (applications, members) | `docs/APPLICATIONS_SHEET.md` |
| Game rules, data model, visual style | `docs/poker/SPEC.md`, `docs/poker/STYLE_GUIDE.md`, `game/README.md` |
| Auth email template | `supabase/templates/` |
| History (why things are the way they are) | `docs/history/` |
