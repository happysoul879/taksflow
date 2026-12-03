# TASKFLOW PRO

A responsive task manager with cloud accounts, per-user task sync, and installable PWA support.

## Features
- Email/password authentication via Supabase Auth
- Private cloud tasks in the `taskflow_pro_tasks` table (RLS enforced)
- Existing local tasks migrate to the first signed-in account when that account has no cloud tasks
- Dashboard, calendar, task filters, recurring tasks, reminders, import/export, and themes
- Installable Progressive Web App shell

## Setup
1. Serve this repository over HTTPS (Vercel is recommended).
2. Supabase project URL and publishable key are configured in `index.html`.
3. Enable email/password authentication in Supabase Auth.
4. Keep RLS enabled on `public.taskflow_pro_tasks`; do not expose a service-role key in frontend code.

The PWA caches the app shell. Cloud task operations require an internet connection. Browser reminders require the app to remain open.
