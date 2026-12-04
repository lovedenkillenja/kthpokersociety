# Website (`index.html`)

One file with all CSS and JS inline (~85 KB). Board photos in `assets/board/`. Fonts: Libre Caslon Display (headings) and Hanken Grotesk (body) from Google Fonts. English only. Still `<meta name="robots" content="noindex">`.

## Design
Merged design "v3" (Nov 2026): prototype 1's navy palette, logo and game-tree hero illustration, with prototype 2's airy spacing and light colour breaks (`band--light`). Dark sections use `band--deep`. Play money only: never copy that suggests real stakes.

## Structure
| Section id | Page (`data-page`) | Content |
|---|---|---|
| hero | home | headline, "Become a member", "Our team roles" |
| `about` | home | what the society is |
| `what-we-do`, `events` | events | formats; events list (empty state until there are dates) |
| `board` | board | board members with photos |
| `roles` | board | "Team roles": five roles, closed notice |
| `apply` | board | application form, **`hidden` since 2026-12-05** |
| `partners` | partners | sponsor pitch, contact |
| `faq` | faq | questions and answers |

Dialogs: `account-dialog` (sign up, code verification, login, password reset, member view) and `privacy-dialog` (privacy notice; keep it accurate whenever data handling changes).

**Desktop (>= 961px):** sections are grouped into pages by `data-page` and switched with hash routing (`#about`, `#events`, `#board`, `#roles`, `#partners`, `#faq`; `#apply` maps to the roles page). Back/forward and direct links work. **Mobile and no-JS:** one long page. Menu item "Game soon" is not a link until the game launches.

## Accounts (members project)
supabase-js 2.45.4 (jsDelivr, SRI). Sign-up requires exactly `@kth.se` (helper `game/lib/kth-email.js`, also enforced by triggers in the database) and verification with the code from the "Confirm signup" email (`supabase/templates/confirm-signup.html`). After login the page calls the `welcome` Edge Function once per session.

## Applications (applications project)
The form posts multipart to the `apply` Edge Function: name, email, LinkedIn and a PDF CV (max 5 MB) are required; phone, programme, GitHub, hours per week and motivation are optional. The five roles are ranked by drag and drop (arrow buttons for keyboard users); first choice → `role`, full order → `role_ranking`. Allowed role values are enforced by a CHECK constraint: Strategy & Research, Events & Tournaments, Sponsorships & Partnerships, Marketing & Community, Tech & Development.

**Reopening applications:** remove `hidden` from `<section id="apply">`, put back the Apply buttons in `#roles` (`<a class="btn btn--ghost btn--small" href="#apply" data-role="…">Apply</a>` per role) and "Start your application", and revert the copy changes in the nav ("Team"), hero ("Our team roles"), roles heading and notice, FAQ and member card. The commit "Close team applications on the website" (2026-12-05) shows every line: `git log --grep "Close team applications"`. Check that the applications Supabase project is not paused first.

## Checks before merging a website change
`node --test`; open the page at 375px and 1280px (no console errors, no horizontal scroll on mobile; `python3 -m http.server` + Playwright); keyboard focus visible; `prefers-reduced-motion` respected.
