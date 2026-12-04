# KTH Poker Society

Website and play-money poker game for KTH Poker Society, a student association at KTH Royal Institute of Technology.

- Live: https://kthpokersociety.se (Cloudflare Pages, deploys from `main`).
- Start here: `docs/PROJECT.md` (what is where, current state, open issues), then `AGENTS.md` (rules for agents).
- No build step. `index.html` is the website, `game/` the game, `functions/` + `shared/` the Cloudflare middleware, `supabase/` the databases and Edge Functions.
- Tests: `node --test` from the repo root.
