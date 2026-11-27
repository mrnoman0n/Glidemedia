# GlideMedia — Outcome-Driven Digital Growth Agency Website

A minimalist, outcome-focused agency website, private admin dashboard, and custom Google Calendar booking system built with React, Tailwind CSS, Three.js / React Three Fiber, Motion, and Supabase (100% free tier compatible).

---

## Tech Stack

- **Frontend:** React 19 (JavaScript), Vite, Tailwind CSS v4, React Router, Lucide React
- **3D & Motion:** Three.js, React Three Fiber, Drei, Motion for React (`prefers-reduced-motion` aware)
- **Backend & Database (Free Tier):** Supabase PostgreSQL + Row Level Security (RLS), Supabase Authentication, Supabase Edge Functions (Deno)
- **Calendar & Email:** Google Calendar REST API (`fetch` + Web Crypto JWT), optional Resend email delivery

---

## 1. Local Development Setup

### Prerequisites
- Node.js 20+
- npm 10+
- Supabase CLI (`npm install -g supabase` or `npx supabase`)

### Install Dependencies

```bash
npm install
```

### Frontend Environment Variables

Copy `.env.example` to `.env` and add your Supabase **Project URL** and **Anon / Publishable Key** (Supabase Dashboard → Project Settings → API):

```bash
cp .env.example .env
```

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

Start the frontend dev server:

```bash
npm run dev
```

---

## 2. Supabase Project Setup (Free Tier)

1. Create a free project at https://supabase.com.
2. Open **SQL Editor** in your Supabase Dashboard and execute the entire contents of `supabase/schema.sql`.
   - This creates `admins`, `leads`, `appointments` (with a unique active-slot index to prevent double-booking), `portfolio`, `testimonials`, and `settings`, along with strict Row Level Security policies.
3. In **Authentication → Providers**, keep **Email** enabled. Under **Authentication → Settings**, disable public user sign-ups if desired (since `/admin` has no public sign-up UI).
4. Create your single administrator user in **Authentication → Users → Add User**.
5. Copy that user's **User UID** and insert them into `public.admins` in the SQL Editor:

```sql
insert into public.admins (user_id, email)
values ('YOUR-ADMIN-USER-UUID', 'admin@yourdomain.com');
```

---

## 3. Google Calendar Booking Setup

Google Calendar is the single source of truth for availability, slot calculation, and double-booking prevention.

### Option A — Service Account (Recommended for Google Workspace or Shared Calendars)
1. In Google Cloud Console, enable the **Google Calendar API**.
2. Create a Service Account and download its JSON key.
3. Open your target Google Calendar → **Settings and sharing** → **Share with specific people** → add the service account email with **Make changes to events** permission.
4. Copy the Calendar ID (your email or `...group.calendar.google.com`).

### Option B — OAuth2 Refresh Token (Recommended for `@gmail.com` if sending external calendar invites)
1. Create OAuth 2.0 Client credentials in Google Cloud Console with scope `https://www.googleapis.com/auth/calendar`.
2. Generate a refresh token for your GlideMedia Google account.

### Deploy Edge Functions & Set Secrets

Copy `supabase/functions/.env.example` to `supabase/functions/.env`, fill in your Google Calendar (and optional Resend) secrets, then run:

```bash
npx supabase login
npx supabase link --project-ref YOUR_PROJECT_REF
npx supabase secrets set --env-file supabase/functions/.env

npx supabase functions deploy submit-lead --no-verify-jwt
npx supabase functions deploy get-availability --no-verify-jwt
npx supabase functions deploy create-booking --no-verify-jwt
npx supabase functions deploy cancel-booking
```

*(Note: `cancel-booking` verifies the admin JWT directly in code; `submit-lead`, `get-availability`, and `create-booking` are public endpoints called by website visitors.)*

### Apple Calendar Synchronization
- Apple Calendar does **not** require a separate iCloud CalDAV integration.
- Add your GlideMedia Google account to **System Settings / Calendar → Internet Accounts** on macOS or iOS.
- All strategy calls booked through `/book-a-call` are written to Google Calendar and sync automatically to Apple Calendar on your devices.

---

## 4. Optional Email Notifications

Email notifications are **off by default** and configurable inside `/admin` → **Content & Settings**.

Every contact submission and booking is always saved in PostgreSQL and visible in `/admin` even without email configured.

To enable email notifications:
1. Add `RESEND_API_KEY` and `EMAIL_FROM` to `supabase/functions/.env` and push secrets with `npx supabase secrets set --env-file supabase/functions/.env`.
2. Sign in to `/admin`, open **Content & Settings**, enter your notification recipient email, and enable the desired toggles.

---

## 5. Build, Test & Static Hosting

```bash
npm run lint
npm test
npm run build
```

Deploy the compiled `dist/` folder to any free static host (Vercel, Netlify, Cloudflare Pages, or Firebase Hosting Spark plan) with SPA routing configured to serve `index.html`.
# Glidemedia
