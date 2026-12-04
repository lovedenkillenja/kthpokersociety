# Databases: where things are and how to look at them

There are two separate Supabase projects (Postgres + Auth). Both belong to the same Supabase organization, owned by Love's Supabase account.

| Project | Id | Region | Contains |
|---|---|---|---|
| "KTH Poker Society – Members & Game" | `tibyyjnghhwwcxvlwmiq` | eu-west-3 | Auth users, `members`, chips (`chip_ledger`), poker tables, hands, referrals. Edge Functions `table`, `act` (game), `welcome` (notice mail + member sheet) |
| "KTH Poker Society – Applications" | `hrdqlaurdzyueviplbmj` | eu-north-1 | `board_applications`, private storage bucket `applicant-cvs`. Edge Function `apply` |

Both are on the free plan in the same organization, owned by Love's Supabase account. Free projects pause after a week without activity; restore from the dashboard.

Schema snapshots (structure only, no data): `supabase/schema/members-project.md` and `supabase/schema/applications-project.md`. They are the reference for what the migration files do not cover.

## Migrations: which file belongs to which project
All files are in `supabase/migrations/` and all are applied. Never edit an applied file; add a new one.
- **Applications project:** files whose name contains `applications_` (`20261116120000_applications_ip_hash`, `20261116120100_applications_insert_via_function_only`, `20261116130000_applications_cv_upload`). The first two migrations of that project (`create_board_applications`, `board_applications_extra_fields`) were applied before the repo tracked migrations and exist only in the database history and the schema snapshot.
- **Members project:** every other file. The project's first migration (`create_members`) and two small fixes applied on 2026-11-02 (`m7_1_fix_redeem_btrim`, `m7_1_referral_config_search_path`) are not separate files; their effect is in `20261102170000_m7_1_referrals.sql` and the schema snapshot.
- Dry-run scripts used before applying: `supabase/checks/*_rollback_test.sql`. Chip conservation check: `supabase/checks/chip_conservation.sql`.

## Edge Functions
Source in `supabase/functions/` (`_shared/` is used by all four; `supabase/config.toml` sets the entrypoints and `verify_jwt`). Deploy with the Supabase CLI on Love's Mac (`supabase functions deploy <name> --project-ref <id>`, needs `supabase login`) or the Supabase MCP `deploy_edge_function`. `table`, `act`, `welcome` require a signed-in user (JWT); `apply` does not (honeypot, fill-time check and hashed-IP rate limit instead).

Secrets are set per project (Supabase dashboard → Edge Functions → Secrets, or `supabase secrets set`). Names only, never values in the repo: `MAIL_TRANSPORT` (`resend`), `RESEND_API_KEY`, `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME`, `SOCIETY_NOTICE_ADDRESS`, `WELCOME_MEMBER_MAIL` (unset = off), `SHEET_WEBHOOK_URL`, `SHEET_WEBHOOK_TOKEN`, `APPLY_IP_SALT`. `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are provided by Supabase. Mail goes through Resend from `onboarding@resend.dev`, which only delivers to the society inbox until the domain is verified at Resend.

Auth email template ("Confirm signup", with the sign-up code): `supabase/templates/`. Auth settings (Site URL `https://kthpokersociety.se`, redirect URLs, SMTP) are dashboard-only; ask Love before changing them.

## How to see the data

**In the browser (Love):** log in at https://supabase.com/dashboard with the owner account.
- Applications that came in: https://supabase.com/dashboard/project/hrdqlaurdzyueviplbmj/editor, then the table `board_applications`. Sort by `created_at`.
- Members and chips: https://supabase.com/dashboard/project/tibyyjnghhwwcxvlwmiq/editor
- Registered logins (Auth users): Authentication, Users, in each project's dashboard.
- Any query: `.../project/<id>/sql/new` (SQL editor). Example queries below.
- Logs (errors from Edge Functions, auth, API): Logs in the dashboard.

**Why the website cannot show it:** the public site only has the publishable (anon) key. In the applications project anon may only INSERT; nobody can read applications through the API. That is on purpose (personal data). Reading needs the dashboard, the service role key, or the Supabase MCP in an agent session. A small admin page could be added later, but it needs real authentication first.

**Agents:** use the Supabase MCP (`execute_sql`, `list_tables`, `apply_migration`, `get_advisors`, `query_logs`). Look at counts and aggregates first; do not copy personal data into the repo, logs or prompts.

## Useful queries

Applications project (`board_applications`):
```sql
-- newest first, short view
select created_at, full_name, role, hours_per_week, program
from public.board_applications order by created_at desc;

-- how many applications per first-choice role
select role, count(*) from public.board_applications group by 1 order by 2 desc;

-- one person's full answer (replace the name)
select * from public.board_applications where full_name ilike '%name%';

-- full ranking of the five roles per applicant
select full_name, role_ranking from public.board_applications order by created_at desc;
```

Members project:
```sql
select count(*) from public.members;                                  -- number of members
select created_at::date, count(*) from public.members group by 1 order by 1;   -- signups per day
select * from public.get_leaderboard(20);                              -- leaderboard (opted-in members)
select source, count(*), sum(delta) from public.chip_ledger group by 1;       -- chips by source
select status, count(*) from public.poker_tables group by 1;           -- tables by status
select count(*) filter (where rewarded_at is not null) rewarded, count(*) total from public.referrals;
```
Chip conservation check: `supabase/checks/chip_conservation.sql` (run in the SQL editor; every check should report zero).

## Rules of thumb
- Never write chips outside the ledger functions. Balance = `sum(delta)` in `chip_ledger`.
- Deleting a user in Auth cascades to `members`, ledger, profile, hole cards, referrals. `poker_tables.host_id` and `table_seats.member_id` are `ON DELETE RESTRICT`, so remove a member's seats and tables first. Deleting is irreversible: ask Love first.
- Free-plan projects pause when inactive. A paused applications project makes the website form fail. Restore it from the dashboard (or the MCP `restore_project`; it takes a few minutes).
- After any DDL change run `get_advisors` (security) and fix what you caused. Known and accepted warnings: the three referral functions and `get_leaderboard` are callable by signed-in users on purpose; leaked-password protection is off.
