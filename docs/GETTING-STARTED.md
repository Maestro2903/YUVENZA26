# Setting it up

[Back to the README](../README.md) · more detail on each step in [SETUP.md](SETUP.md)

## Every key you need

Copy the template and fill it in as you complete the setup steps:

```bash
cp .env.example .env.local
```

| Variable | Required for | Where to get it | Notes |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_SITE_URL` | correct OG/share URLs | you choose | `http://localhost:3000` locally, your domain in prod |
| `NEXT_PUBLIC_SUPABASE_URL` | everything backend | Supabase → Project Settings → API | safe to expose |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | browser + server reads | Supabase → Project Settings → **API Keys** | new-style `sb_publishable_…`; the legacy `NEXT_PUBLIC_SUPABASE_ANON_KEY` also works. Safe to expose - RLS applies |
| `SUPABASE_SECRET_KEY` | admin features, payments, tickets | same page → **Secret keys** (`sb_secret_…`) | **SERVER-ONLY. Bypasses RLS. Never `NEXT_PUBLIC_`, never committed.** Legacy name `SUPABASE_SERVICE_ROLE_KEY` also works |
| `APP_ENCRYPTION_KEY` | Razorpay credential storage **and** QR pass signing | generate: `openssl rand -base64 32` | server-only, 32 bytes. Rotating it invalidates stored credentials (re-enter them) and re-issues passes automatically. **Must be identical on every deployment** |
| `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` | optional | Razorpay dashboard → API Keys | env **fallback** only - the admin panel stores keys encrypted in the DB and those win |
| `RAZORPAY_WEBHOOK_SECRET` | optional | you choose; set the same string in the Razorpay webhook | can also be stored via the admin panel |
| `EMAIL_FUNCTION_URL` / `EMAIL_FUNCTION_SECRET` | confirmation emails | printed when you deploy `google-cloud/email-function` | unset = emails silently skipped, nothing breaks |
| `DEPLOY_TARGET` | split hosting only | `site` or `admin` | leave unset locally; see "Two Vercel projects" below |

On **Vercel**: Project → Settings → Environment Variables (Production + Preview), then redeploy. `DEPLOY_TARGET` must be present at **build** time.

## Setup, step by step

### 1. Supabase (database, auth, storage) - ~10 minutes

1. Create a project at [supabase.com](https://supabase.com).
   *Pick a region near your users* (e.g. `ap-south-1` Mumbai for Chennai) - every admin action pays the round trip.
2. **Apply the schema**: SQL Editor → paste **`supabase/apply_all.sql`** → Run.
   (That file = migrations `0001`–`0007` + seed. On an existing database run only the numbered `supabase/migrations/000N_*.sql` files you haven't applied yet, in order.)
3. Copy the URL + publishable key + secret key into `.env.local`.
4. **Create your super admin**: Dashboard → Authentication → Users → Add user (email + password, auto-confirm), then in the SQL editor:
   ```sql
   select public.promote_to_super_admin('you@example.com');
   ```
5. Sign in at `/admin/login`. Invite everyone else from **Admin → Users** - no more SQL needed.
6. Recommended: Authentication → Sign In / Providers → **disable public email sign-ups** (admins are created from the panel; visitors use Google).

What the migrations create: 13 RLS-protected tables (content, events, orders, payments, per-event check-ins, live slot counters, encrypted secrets), a public `media` storage bucket (10 MB, images only), Realtime streaming on slot counters, and defense-in-depth triggers (publish permission, role-escalation guard, Google domain restriction, slot counting). Details: [docs/SETUP.md](SETUP.md).

### 2. Google sign-in for visitors - ~10 minutes

1. [Google Cloud Console](https://console.cloud.google.com) → OAuth consent screen (External, publish) → Credentials → **OAuth client ID** (Web application):
   - Authorized JavaScript origins: `https://<your-domain>` and `http://localhost:3000`
   - Authorized redirect URI: `https://<project-ref>.supabase.co/auth/v1/callback`
2. Supabase Dashboard → Authentication → Sign In / Providers → **Google** → enable, paste Client ID + secret.
3. Done - the domain restriction (`@citchennai.net`) is already enforced by a database trigger and is editable in **Admin → Settings → Registration** (`*` allows any domain).

### 3. Razorpay payments - ~5 minutes

1. Razorpay dashboard → API Keys (start with `rzp_test_…`).
2. Enter key id + key secret in **Admin → Settings → Razorpay payments**. They are AES-256-GCM encrypted with `APP_ENCRYPTION_KEY` and never return to any browser.
3. Webhook: Razorpay dashboard → Webhooks → Add:
   - URL `https://<your-site>/api/webhooks/razorpay`
   - Events: `payment.captured`, `payment.failed`, `payment.refunded`, `order.paid`
   - Secret: any strong string → save the same value in the admin panel.
4. No keys configured = demo mode (registrations recorded, clearly labelled, no charge).

### 4. Confirmation emails - ~10 minutes, free tier

1. Gmail account → enable 2FA → create an **App password**.
2. Host the sender - pick ONE (full walkthrough in [google-cloud/email-function/README.md](../google-cloud/email-function/README.md)):
   - **Render (recommended, no CLI):** render.com → **New → Blueprint** →
     select this repo → Apply. The `render.yaml` blueprint creates the free
     `yuvenza-email` web service; then set `GMAIL_USER` +
     `GMAIL_APP_PASSWORD` in its Environment tab and copy the generated
     `EMAIL_SHARED_SECRET`.
   - **Google Cloud Functions:**
     ```bash
     cd google-cloud/email-function
     gcloud functions deploy yuvenza-send-confirmation --gen2 --runtime=nodejs20 \
       --region=asia-south1 --source=. --entry-point=sendConfirmation \
       --trigger-http --allow-unauthenticated \
       --set-env-vars GMAIL_USER=...,FROM_NAME="Yuvenza",GMAIL_APP_PASSWORD=...,EMAIL_SHARED_SECRET=$(openssl rand -hex 32)
     ```
3. Put the service URL + the shared secret into `EMAIL_FUNCTION_URL` / `EMAIL_FUNCTION_SECRET` on Vercel and redeploy.
4. Preview the template anytime: `node scripts/email-demo.mjs` → HTML + PDF in `~/Downloads`.

Emails fire on every paid order (checkout, verify, webhook, mark-paid, comp) - idempotent, never double-sent, never blocking a payment. Gmail caps ~500 mails/day.

### 5. Vercel deployment

1. Import the repo, set the env vars above, deploy.
2. Dashboard toggles (one time): sidebar → **Analytics** → Enable; sidebar → **Speed Insights** → Enable; Team Settings → **Alerts** → add a 5xx error-anomaly rule.
3. Tracing and structured error logs work out of the box (`instrumentation.ts`); debug with `vercel logs --query '"yuvenza.request-error"' --since 1h`.

**Two Vercel projects (optional):** the admin panel is fully isolated and can be hosted separately. Import the same repo twice; set `DEPLOY_TARGET=site` on the public project (all `/admin` routes 404) and `DEPLOY_TARGET=admin` on the panel project (`/` redirects to `/admin`, e.g. at `admin.yourdomain.com`). Unset = combined (local dev).

## Before going live

- [ ] Apply all migrations (`supabase/apply_all.sql` fresh, or `0002`–`0007` on the existing DB) and promote your super admin.
- [ ] Set every env var on Vercel ([setup](GETTING-STARTED.md#every-key-you-need)) - same `APP_ENCRYPTION_KEY` everywhere.
- [ ] Enable the Google provider; add your production domain to the Google OAuth client.
- [ ] Enter live Razorpay keys in Admin → Settings; point the webhook at production; do one real ₹1 test end-to-end (pay → email → QR → scan → refund).
- [ ] Deploy the email function and set its env vars.
- [ ] Enable Analytics + Speed Insights; add a 5xx alert rule.
- [ ] Set the registration close date, venues, capacities, images and rules per event.
- [ ] Create the gate_staff role and brief volunteers on `/admin/checkin`.
- [ ] Upload real photography via Admin → Media.
- [ ] Verify Supabase backups/PITR are enabled for fest week.
- [ ] Confirm licensing for the bundled typefaces (see Credits).
