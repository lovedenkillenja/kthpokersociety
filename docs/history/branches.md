# Old branches retired in the cleanup of 2026-12-05

To be deleted on GitHub by Love (Branches page, trash icon); agents could not delete them through the session's GitHub proxy. All work below was merged into the live site before deletion (checked with `git rev-list`; `poker-game` had two commits whose content was superseded by later versions on the live branch). Any of them can be restored with `git push origin <sha>:refs/heads/<name>` as long as GitHub keeps the commits (they stay reachable from `main` where merged).

| Branch | Last commit | Date | What it was |
|---|---|---|---|
| `main` (old content) | `bf1f8ce8c6` | 2026-11-01 |Prototype 2 (old). Not deleted: `main` now holds the live site; this commit is kept as a parent in its history |
| `build-kth-website-870018167465421569` | `bcfee9d488` | 2026-11-01 |Prototype 2 build (PR #1) |
| `poker-game` | `e5aa3b6c50` | 2026-11-02 |Where the game was built (M1 to M7.1) |
| `poker-game-workspace` | `8fca1c568f` | 2026-11-02 |Antigravity/Gemini workspace for the game |
| `v3-merged-design` | `a36081243d` | 2026-12-05 |Live site Nov 2026 to 5 Dec 2026 (Netlify production branch); last commit before the cleanup |
| `work/applications-sheet` | `77e406dffe` | 2026-11-16 |Applications copied to Google Sheets |
| `work/kth-only-membership` | `ba46753878` | 2026-11-19 |KTH-only sign-up with email code |
| `work/mail` | `6ce6dba8ac` | 2026-11-16 |Resend notice mails, `apply` Edge Function |
| `work/practice-mode` | `52b2762259` | 2026-11-16 |Practice mode against bots |
| `work/wave1` | `440fad4621` | 2026-11-14 |Security headers, assets out of index.html |
| `work/wave2` | `9d34ad81ee` | 2026-11-14 |Table and lobby redesign, stakes, timeout fixes (PR #3) |
| `work/wave3` | `abd4b9d2cc` | 2026-11-16 |Chips, sound, animation, open lobby |
| `work/welcome-ping` | `99e3d5e97f` | 2026-11-16 |`welcome` Edge Function |
| `work/cleanup` | `b71ee31599` | 2026-12-05 | The cleanup itself (now in `main`) |

`work/cloudflare` is kept until Cloudflare's production branch is switched to `main` (see `docs/HOSTING.md`), then deleted.

Last commit with the Netlify config (`netlify.toml`, `netlify/edge-functions/game-gate.js`) and the prototype-era docs: `a36081243d` (`v3-merged-design`, 2026-12-05).
