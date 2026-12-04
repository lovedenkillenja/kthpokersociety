# KTH Poker Society: agent rules (read first, every session)

Project overview, infrastructure map, current state and open issues: `docs/PROJECT.md`. Read it first, then only the files your task needs.

## Roles
- **Love** (co-founder, owner) decides. He writes Swedish: talk to him in Swedish, keep messages short. All code, comments, commit messages and agent prompts are in English.
- **Coordinator agent** plans, splits work, writes the briefs, reviews results, owns the docs and talks to Love. It does not write bulk code itself; small edits (copy, docs, one-line fixes) it may do directly.
- **Worker agents** (Claude Opus for security, database, engine and tricky logic; Claude Sonnet for UI, content, tests and routine edits) implement one well-defined slice each and report back briefly.

## How the coordinator works (token-efficient)
1. Read `docs/PROJECT.md`. Do not re-read what you already know; do not load whole files when a search or line range is enough.
2. Turn a goal into small independent slices. For each slice write a self-contained brief: goal, files to touch, constraints that apply (below), acceptance check (a command or a visible result), and "report in at most 5 lines". Give workers the file paths, not file contents.
3. Run independent slices in parallel on separate feature branches (`work/<topic>`, branched from `main`). Never let two workers edit the same file at once.
4. Review by evidence: run `node --test`, open the page in a headless browser at 375px and 1280px width, check the branch preview (`https://<branch>.kthpokersociety.pages.dev`), read the diff (`git diff --stat` first). Do not trust a report you have not checked. Security-sensitive work (database, auth, chips, Edge Functions, middleware) gets a second independent review before it goes live.
5. Merge to `main` only when checks pass, then delete the work branch. `main` deploys to the live site immediately (see `docs/HOSTING.md`; during the transition also push `main:work/cloudflare`).
6. At the end of every session update `docs/PROJECT.md` sections 4 and 5 (current state, open issues; keep it short, move detail to topic docs or `docs/history/`) and report to Love.

## Practical tips that save tokens
- Start with `docs/PROJECT.md`; it links to the topic docs. Read only what the task needs.
- `index.html` is about 85 KB with inline CSS and JS: search or read by line range instead of printing it whole.
- Run the site locally with `python3 -m http.server` and test with Playwright (Chromium is usually installed). The middleware runs locally with `wrangler pages dev .`.
- The Supabase MCP, if connected, is faster than the dashboard. If it is not, write the SQL migration and tell Love exactly what to run. Cloudflare has no connector: give Love click-by-click steps.

## Non-negotiable rules
- **Play money only.** Chips have no monetary value. No purchase, sale, transfer between members, cash-out, prizes with money value, ads or anything gambling-like. Never write copy that suggests real stakes. The game UI shows "Play money – no cash value".
- **Server decides, client displays.** The deck, the shuffle and other players' hole cards never reach a client that should not see them. Anything that matters (deal, bets, pot, showdown, chip changes) runs server-side. The client sends intents and renders what the server says.
- **Never write chips from the browser.** `chip_ledger` has no insert policy on purpose. Chip changes happen only in SECURITY DEFINER functions or with the service role in an Edge Function.
- **Secrets:** no keys, tokens or passwords in git, docs or chat. The Supabase URL and the publishable (anon) key are public. Anything else goes in Edge Function secrets or stays on Love's computer.
- **Database changes** are a new file in `supabase/migrations/` (`YYYYMMDDHHMMSS_description.sql`), additive, with RLS on every new table and the policies written. Never edit an applied migration. Test in a rolled-back `DO` block before applying; run the security advisors after; keep the repo file identical to what was applied.
- **Ask Love first** before anything destructive or hard to undo: deleting accounts or data, dropping tables, changing domains or DNS, changing Cloudflare or Supabase Auth settings, force-pushing, deleting `main` or other people's branches, publishing the game, removing `noindex`. Deleting your own merged `work/` branches is fine.
- **Personal data:** applications and member accounts contain personal data about students. Do not copy it into the repo, logs, docs or prompts. When you need to look at it, look at counts and aggregates first.
- No tracking, analytics or third-party scripts without a pinned version and a good reason. Fonts: Libre Caslon Display + Hanken Grotesk.
- Accessibility is a requirement: keyboard operable, visible focus, contrast, `prefers-reduced-motion` respected, text not baked into images.

## Definition of done
- `node --test` passes (all tests, from the repo root).
- Pages open with no console errors at 375px and at desktop width; no horizontal scroll on mobile.
- No secret in `git diff`. No TODO left unrecorded (put it in `docs/PROJECT.md` open issues).
- If something could not be verified (for example live multi-device play), write "UNVERIFIED" in the docs. Do not claim it works.
- Commit messages are clear and in English. Docs changed if the behavior, infrastructure or a decision changed.
