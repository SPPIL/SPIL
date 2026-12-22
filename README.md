# Unified Business Management Dashboard (Ready for GitHub Pages)

Combines **Store IN/OUT Register** (`IN OUT REGISTER.html`) and **Sales & Production Tracker** (`Sales-Production.HTML`) with **Supabase Auth**, **RLS**, **ADMIN/ASSISTANT roles**, and **safe localStorage-to-Supabase migration**.

## Quick Setup
1. Open **Supabase SQL Editor** and run `supabase/migrations/001_init_unified_schema.sql`.
2. Edit `js/config.js` with your `SUPABASE_URL` and `SUPABASE_ANON_KEY` (never use `service_role`).
3. Create your Admin user in **Supabase Auth → Users**, then run:
   ```sql
   update public.profiles set role = 'admin', active = true where email = 'your-admin@example.com';
   ```
4. Push this folder to GitHub and enable **GitHub Pages** (`Settings → Pages → main / root`).
5. Add your GitHub Pages URL to **Supabase Auth → URL Configuration** (Site URL & Redirect URLs).
6. Sign in as **ADMIN** and click **Import Local Data to Supabase** once to migrate existing browser records without deleting cloud data.
