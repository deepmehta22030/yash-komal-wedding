# Yash & Komal Wedding Invitation — Vercel + Supabase

This is the existing wedding invitation website packaged for Vercel. It keeps the current design, photos, English/Hindi/Gujarati toggle, event pages, animated map journey, directions link, gallery lightbox and calendar download. RSVP and guestbook now use a shared Supabase database through secure Vercel API routes.

## Included

- `index.html` — public wedding invitation.
- `admin.html` — private host dashboard for RSVP responses and guestbook moderation.
- `api/rsvp.js` — saves guest RSVPs.
- `api/wishes.js` — saves wishes and returns only host-approved messages.
- `api/admin-rsvps.js` — private RSVP list.
- `api/admin-wishes.js` — private wish moderation.
- `supabase-schema.sql` — database tables and security setup.
- `.env.example` — required environment variable names.

## 1. Create the database

1. Sign in to [Supabase](https://supabase.com/) and create a new project.
2. Open **SQL Editor → New query**.
3. Paste all of `supabase-schema.sql` and click **Run**.
4. Open **Project Settings → API** and copy:
   - Project URL
   - `service_role` secret key (sometimes labelled secret key; never use the anon/publishable key here).

## 2. Run in VS Code

Install Node.js 20 or newer. Open this folder in VS Code, then run:

```bash
npm install
```

Copy `.env.example` to `.env.local`, then fill in the actual values:

```env
SUPABASE_URL=https://YOUR-PROJECT.supabase.co
SUPABASE_SERVICE_ROLE_KEY=YOUR_SUPABASE_SERVICE_ROLE_SECRET
ADMIN_ACCESS_TOKEN=make-a-long-random-private-password
```

Never commit `.env.local` or share the service-role key.

Install Vercel CLI and run locally:

```bash
npm install -g vercel
vercel dev
```

Open the local URL printed by Vercel. Test:
- submit an RSVP on the invitation;
- submit a guestbook message;
- open `/admin.html`, enter your `ADMIN_ACCESS_TOKEN`, and confirm the RSVP appears;
- approve a guestbook wish and confirm it appears publicly after refresh.

## 3. Publish on Vercel

1. Create a private GitHub repository and upload this project folder. Do not upload `.env.local`.
2. In [Vercel](https://vercel.com/), choose **Add New → Project** and import the GitHub repository.
3. Framework preset: **Other**. Build command: leave blank. Output directory: leave blank. Install command: `npm install`.
4. In **Project → Settings → Environment Variables**, add:
   - `SUPABASE_URL`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `ADMIN_ACCESS_TOKEN`
   Add them to Production (and Preview/Development if needed).
5. Deploy. After any environment variable change, redeploy.

Your public invitation will be at the Vercel domain. The private host dashboard is at `/admin.html`.

## How the database works

- RSVP records are stored in `public.rsvps`.
- Guest wishes are stored in `public.wishes`.
- Guest wishes start as `approved = false`; the hosts approve or hide them in `/admin.html`.
- Only the server-side Vercel functions use the Supabase service-role key. It is never included in public HTML or browser JavaScript.
- The database tables have Row Level Security enabled and no public policies. Do not disable RLS or expose the service-role key.

## Buttons and interactions

The invitation's existing controls are wired: ribbon reveal, language switch, event cards and back buttons, photo gallery/lightbox, calendar download, directions, animated map journey, RSVP and guestbook. The RSVP and guestbook submit to the database. The map animation and map tiles require an internet connection.

## Before sharing with guests

- Submit one test RSVP and remove it from Supabase if desired.
- Check the venue destination and map marker on a phone.
- Add confirmed accommodation/contact details if you want them displayed.
- Keep `/admin.html` and `ADMIN_ACCESS_TOKEN` private. Use a strong unique token.
- Wedding invitation website for Yash & Komal.
