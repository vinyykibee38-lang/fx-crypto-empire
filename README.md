# FX & Crypto Empire — secure website starter

A responsive member website starter for **FX & Crypto Empire**. It includes email/password registration and login, free-member access, admin-controlled VIP approval, signal publishing, and GOLD SNIPER ACADEMY lesson publishing. It is designed for phone and desktop screens.

## Important status

This is a source-code starter, not a live hosted website. It becomes functional after you connect a Supabase project and deploy it to a hosting provider. No domain or payment gateway is included. VIP payment collection is intentionally postponed.

## Features

- Anyone can register and receive Free Member access.
- The configured administrator email is `vinyykibee38@gmail.com`.
- The administrator can approve/remove VIP access and suspend/reactivate accounts.
- Admin can publish FREE or VIP BUY/SELL signals with Entry, SL, TP1, TP2 and TP3.
- Admin can publish FREE or VIP academy lessons.
- Database Row Level Security protects VIP content and admin actions on the server side.
- No passwords or service-role keys are stored in this frontend project.

## Setup

1. Create a project at [Supabase](https://supabase.com) and confirm the project is in a region you prefer.
2. In Supabase, open **SQL Editor**, paste all of `supabase/schema.sql`, and run it.
3. In Supabase **Authentication → URL Configuration**, add your eventual website URL to the allowed redirect URLs. During local testing, add `http://localhost:5173/**`.
4. In Supabase **Authentication → Providers → Email**, decide whether to require email confirmation. For a public website, email confirmation is recommended.
5. Copy `.env.example` to a new file named `.env` in the project root. Set:
   - `VITE_SUPABASE_URL` to your Supabase Project URL.
   - `VITE_SUPABASE_ANON_KEY` to your Supabase publishable/anon key.
6. Install Node.js on your computer, open a terminal in this folder, and run:

   ```bash
   npm install
   npm run dev
   ```

7. Open the local URL printed by Vite (normally `http://localhost:5173`). Register using `vinyykibee38@gmail.com`, then confirm the email if confirmation is enabled. The database trigger marks this account as the administrator.
8. Test with a different email in a private/incognito browser window. It should receive Free Member access. Sign in as the administrator to approve VIP access.

## Deploy later

Deploy this Vite project to a static host such as Vercel or Netlify. Add the two `VITE_SUPABASE_*` environment variables in the host's project settings, deploy, then add the deployed URL to Supabase Authentication URL Configuration. Connect your custom domain when you purchase it.

## Security notes

- Never put a Supabase `service_role` key in `.env` or frontend code. Use only the publishable/anon key.
- The administrator role is assigned by a database trigger only for `vinyykibee38@gmail.com`; do not add any browser-side admin role selector.
- Keep email confirmation enabled and use a strong, unique password for the admin email.
- The app currently stores lesson text only; chart image uploads and password reset UI can be added in the next build iteration.
- Trading signals are informational/educational, not guaranteed results or personal investment advice.

## Public client lead registration (added)

This build includes a public opt-in form on the sign-in page and an admin-only **Client leads** dashboard tab.

1. In the existing **Tradepro** Supabase project, open **SQL Editor**.
2. Open and run `supabase/client_leads.sql`. This creates `public.clients`, enables RLS, allows public INSERT only for opted-in submissions, and limits lead-list SELECT to the existing administrator policy (`public.is_admin()`). It also adds the supplied Vincent example contact if that email is not already present.
3. Keep the existing `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` values in your hosting environment. The client form uses the same Supabase client as the member website. Use only the public anon/publishable key in the browser; never use the service-role key.
4. Rebuild and redeploy the website. New opt-ins will appear under **Client leads** after the administrator signs in.

The SQL migration is separate from the existing signals/members setup and does not replace those tables or policies. The website source and SQL are included in this ZIP. The Supabase SQL still needs to be run in your Tradepro dashboard and the updated site redeployed; those account-side actions have not been performed from this workspace.
