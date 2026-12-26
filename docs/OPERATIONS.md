# Running it

[Back to the README](../README.md)

## Admin panel sections

| Section | What you can do | Permission |
| --- | --- | --- |
| Dashboard | Counts, revenue, checked-in, recent orders | any role |
| Work / Case studies | CRUD, publish, covers, search/filters | `content.*` |
| Events | CRUD + schedule (date/time pickers), venue, capacity, image, details, rules | `content.*` |
| Site sections | Hero, statement, pillars, quotes, stats, fest/countdown, **announcement banner** | `content.edit` |
| Media library | Drag-drop uploads (progress, validation), alt text, folder filter | `media.*` |
| Orders & payments | Search/filters, live summary cards, CSV export, **mark paid / refund / comp passes / resend email** | `payments.view` / `payments.manage` |
| Gate check-in | Camera QR scanner, per-event check-in, undo, per-event counts | `checkin.verify` |
| Users | Search, role filter, invite, assign roles, deactivate, CSV export | `users.manage` |
| Roles & permissions | Create roles, toggle granular permissions | `roles.manage` (super admin) |
| Settings | Site info, contact email, registration domain + **close date**, encrypted Razorpay keys | `settings.manage` / `payments.manage` |

Default roles: `super_admin` (everything, incl. future permissions), `admin`, `editor`, `viewer` - full matrix in [docs/SETUP.md](SETUP.md). Enforcement is layered: UI → server guards → Postgres RLS + triggers.

## Fest-day runbook

1. Create a **gate_staff** role (Roles & permissions → new role → only `checkin.verify`) and invite volunteers with it - they can scan but never see revenue or attendee exports.
2. Volunteers open **`/admin/checkin`** on their phones, pick their gate's event, tap "Open camera scanner". Green beep = in, amber = already scanned at this event (re-use warning + undo button), low buzz = invalid/not paid/not registered for this gate.
3. Front desk (someone with `payments.manage`): **Mark paid** for verified-but-stuck payments, **comp passes** for judges/guests, **Refund** for cancellations (real Razorpay refund; slot released automatically).
4. Announcements ("gates delayed to 10 AM"): Admin → Site sections → Announcement banner - shows on every public page instantly.
5. Attendee lists: Orders & payments → filter by event → **Export CSV**.

## Editing content & conventions

- All content is editable at `/admin` (see [operations](OPERATIONS.md)). Without Supabase the site renders `lib/content/fallback.ts` - keep it in sync with `supabase/seed.sql`.
- **No en/em dashes in public copy** - commas, full stops or `·`.
- Accent letters in display headings: write `*x*` (`.f-span`) or `*_x*` (spaced) in admin-edited text; in JSX use `<span className="f-span">`.

## Design system

Ink `#1D1D1B` on paper `#CDC6BE`. Display type **Canopee**, body **Editorial New**, numerals/accents **Domaine Display**, wordmark **UnifrakturMaguntia**. Fluid `clamp()`/`vw` sizing, hairline rules, stamp + ripped paper motifs. Public CSS lives in `app/globals.css` (namespaced blocks: `.ho-` home, `.evx-` events showcase, `.evd-` event detail, `.ev-` registration, `.wk-`/`.cs-` work, `.ab-` about); the admin panel uses only `app/(admin)/admin.css` (`adm-` prefix, system fonts).

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `/admin` says "not configured" | Supabase env vars missing - check `.env.local`, restart dev server |
| Sign-in with Google fails instantly | Provider not enabled in Supabase, or redirect URI mismatch in Google Cloud |
| "Only @citchennai.net accounts can register" | Working as intended; change the domain in Admin → Settings → Registration |
| Checkout says demo mode | No Razorpay keys in Admin → Settings (or env) |
| No confirmation emails | `EMAIL_FUNCTION_URL`/`SECRET` unset, or check the Cloud Function logs; use "Resend email" per order |
| QR pass won't load | Order not paid yet, or `APP_ENCRYPTION_KEY` missing/different on this deployment |
| Live slots not updating | Migration `0004` not applied (it adds the Realtime publication) |
| Admin slow | Move the Supabase project to a nearby region; the identity guard is already latency-tuned |
| `ChunkLoadError` locally | Two Next processes fought over `.next` - kill both, `rm -rf .next`, rebuild |
