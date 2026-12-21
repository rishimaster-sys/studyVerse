# StudyVerse starter

A responsive, all-fields student productivity platform concept. Includes an interactive dashboard preview, task checklist, study-session logger, progress view and combined leaderboard mock-up.

## Run locally
1. Install Node.js 20 LTS or newer.
2. Open a terminal in this folder and run `npm install`.
3. Run `npm run dev` and open the local URL printed by Vite.

## Proposed combined leaderboard
- 40% consistency (active days)
- 30% focused study time (daily cap to prevent unhealthy hour-chasing)
- 20% completed tasks
- 10% achievements

## Cloud setup / deployment
The UI currently uses local demo state; it is not yet connected to persistent accounts. The `supabase/schema.sql` file is a starting database schema with row-level security. Next engineering steps: wire Supabase auth and CRUD, implement timezone-safe streaks, create a trusted server-side leaderboard calculation, add privacy controls and moderation, then deploy the Vite build to Vercel. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as environment variables only after creating a Supabase project. Never expose a Supabase service-role key in frontend code.
