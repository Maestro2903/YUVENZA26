<div align="center">

# Yuvenza

The website of Yuvenza, the student youth club of Chennai Institute of Technology. People find an event, pay, and get a QR pass. The club runs the rest from an admin panel.

[![CI](https://github.com/Maestro2903/YUVENZA26/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Maestro2903/YUVENZA26/actions/workflows/ci.yml) ![Next.js 15](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white) ![React 19](https://img.shields.io/badge/React-19-20232a?logo=react) ![TypeScript strict](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-Postgres_+_RLS-1f6f4f?logo=supabase&logoColor=white) ![Razorpay](https://img.shields.io/badge/Razorpay-REST-0C2451?logo=razorpay&logoColor=white)

[**yuvenza26.vercel.app**](https://yuvenza26.vercel.app)

[Architecture](#architecture) · [Quick start](#quick-start) · [Structure](#project-structure) · [Security](#security) · [Deploy](#deployment) · [Docs](#docs)

</div>

<img src="docs/screenshots/home.webp" width="100%" alt="The home page: Yuvenza in tall letters on a paper background, with the club's rainbow mark" />

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/events.webp" alt="Two event cards with the number of slots left on each" /></td>
    <td width="50%"><img src="docs/screenshots/work.webp" alt="The club's past work as a numbered list" /></td>
  </tr>
</table>

<p align="center"><img src="docs/screenshots/phone.webp" width="88%" alt="Home, events and registration on a phone" /></p>

## Features

- **Events** with their own pages, rules, venue and a live count of slots left
- **Google sign-in** limited to one college domain, checked by the app and again by the database
- **Checkout** through Razorpay, with clash checks (two events at the same time) and one pass per person per event
- **Entry passes**: a signed QR code, a PDF ticket and an email
- **Gate scanner** in the browser, with check-in per event and an undo
- **Admin panel**: content, media, orders, refunds, free passes, CSV exports, custom roles
- **Runs with no setup**: without keys it shows built-in content and a labelled demo checkout

## Architecture

```mermaid
flowchart TB
  visitor([Visitor]) --> site
  staff([Organiser / gate staff]) --> mw

  subgraph vercel["Next.js 15 on Vercel"]
    site["Public site<br/>app/(site)"]
    mw["middleware.ts<br/>admin session check"] --> panel["Admin panel<br/>app/(admin)"]
    api["Route handlers<br/>checkout · verify · ticket · webhook"]
    actions["Server actions<br/>permission checked"]
    site --> api
    panel --> actions
  end

  subgraph supabase["Supabase"]
    auth["Auth<br/>Google and email"]
    db[("Postgres<br/>RLS and triggers")]
    rt["Realtime<br/>slot counts"]
    files["Storage<br/>images"]
    db --> rt
  end

  site <--> auth
  mw --> auth
  api --> db
  actions --> db
  actions --> files
  rt -. websocket .-> site
  api <--> rzp["Razorpay"]
  rzp -. webhook .-> api
  api --> mail["Email service<br/>Nodemailer, on Render or Cloud Functions"]
```

It is one codebase with two root layouts, so the public site and the admin panel share no CSS. `DEPLOY_TARGET` can also split them into two Vercel projects.

### Buying a pass

```mermaid
sequenceDiagram
  actor V as Visitor
  participant A as Next.js API
  participant D as Postgres
  participant R as Razorpay
  participant M as Email service

  V->>A: POST /api/checkout (event slugs)
  A->>D: prices, slots left, passes already held
  Note over A: The total is worked out here.<br/>An amount sent by the browser is ignored.
  A->>D: save order (created)
  A->>R: create order
  A-->>V: Razorpay order id
  V->>R: pays
  par Browser comes back
    V->>A: POST /api/checkout/verify
    A->>A: check the HMAC signature
  and Razorpay calls
    R->>A: webhook payment.captured
    A->>A: check the webhook signature
  end
  A->>D: order paid, payment upserted by its id
  D->>D: trigger updates the slot count
  A->>M: send the pass, once
  V->>A: GET /api/ticket/:orderId
  A-->>V: signed QR
```

Either path can finish an order, in any order, and both can run twice. If someone closes the tab after paying, the webhook still completes it. The email is claimed in a single database update, so only one is sent.

### Data model

```mermaid
erDiagram
  orders ||--o{ payments : "paid by"
  orders ||--o{ order_checkins : "scanned at"
  orders }o--o{ events : "event_slugs"
  events ||--|| event_registrations : "live count"
  roles ||--o{ profiles : "has"
  roles ||--o{ role_permissions : "grants"
  permissions ||--o{ role_permissions : ""

  orders {
    uuid id
    uuid user_id
    text status
    int amount "paise"
    text_array event_slugs
    text razorpay_order_id
  }
  payments {
    text razorpay_payment_id "unique"
    text status
    int amount
  }
  events {
    text slug
    int price
    int capacity
    date event_date
    text venue
  }
  order_checkins {
    uuid order_id
    text event_slug "one scan each"
    uuid scanned_by
  }
  event_registrations {
    text event_slug
    int registered
  }
```

Site content (`site_content`, `case_studies`, `media`, `site_settings`) and encrypted keys (`app_secrets`) sit beside these. All 14 tables have row-level security.

## Tech stack

| | |
|---|---|
| App | Next.js 15 (App Router), React 19, TypeScript in strict mode |
| Data, auth, files | Supabase: Postgres, Auth, Realtime, Storage |
| Payments | Razorpay's REST API, no SDK |
| Email | Nodemailer and Gmail, in its own small service |
| Passes | `qrcode` to draw, `jsqr` to read, `jspdf` for the ticket |
| Monitoring | Vercel Analytics, Speed Insights, OpenTelemetry |
| Tests | Vitest: 67 tests on money, passes, roles and clashes |

## Quick start

```bash
git clone https://github.com/Maestro2903/YUVENZA26.git
cd YUVENZA26
npm install
npm run dev        # http://localhost:3000
```

That is enough to look around. For real sign-ins, payments and the admin panel, copy the settings file and follow [the setup guide](docs/GETTING-STARTED.md):

```bash
cp .env.example .env.local
```

| Command | |
|---|---|
| `npm run dev` | Development server |
| `npm run build`, `npm start` | Production build, and serve it |
| `npm run lint`, `npm run typecheck`, `npm test` | The checks CI runs |
| `node scripts/email-demo.mjs` | Preview the confirmation email |

## Project structure

```
app/
├── (site)/                 public pages
├── (admin)/admin/          the panel, and its server actions
├── api/                    checkout, verify, ticket, Razorpay webhook
└── auth/callback/          where Google sends people back
components/                 public parts, and admin/
lib/
├── checkout.ts, ticket.ts  prices and passes, as pure functions
├── events/                 clash and capacity rules, shared by the page and the API
├── razorpay/, security/    signatures, refunds, encryption
├── rbac/                   permissions and server guards
├── content/                queries, and the built-in fallback
└── supabase/               browser, server and service clients
supabase/migrations/        schema, policies, triggers
google-cloud/email-function/  the email service
tests/
```

## Routes

| Route | What it is |
| --- | --- |
| `/` | Home: hero, countdown, statement, pillars, work rail, events band, quotes, stats |
| `/events` | Events showcase: 4:3 images, live slots, details |
| `/events/[slug]` | Per-event page: about, numbered rules, venue, live slots, register CTA |
| `/registration` | Google sign-in, cart, checkout, "Your registrations" + QR passes + PDF |
| `/work`, `/work/[slug]` | Initiatives index + case study template |
| `/about`, `/legal` | About page; terms, refunds, privacy |
| `/auth/callback` | Google OAuth landing (domain re-check) |
| `/admin` | Admin panel (login required; sections below) |
| `/admin/checkin` | Phone-first gate scanner (needs only `checkin.verify`) |
| `/admin/payments/export`, `/admin/users/export` | Filter-aware CSV exports |
| `/api/checkout*` | Order creation / verify / cancel (rate limited) |
| `/api/ticket/[orderId]` | Signed QR pass issuing (paid orders, owner/admin only) |
| `/api/webhooks/razorpay` | Authoritative payment status (signature verified) |

## Security

- **Prices** are worked out on the server from the database. Razorpay signatures are compared in constant time.
- **Passes** hold an order id and an HMAC. The scanner looks the order up, so a copied or home-made QR gets nobody in twice.
- **Roles** are checked in the page, in the server action and by Postgres. Hiding a button is never the only lock.
- **Razorpay keys** are encrypted with AES-256-GCM, in a table no signed-in user can read.
- **The email domain** is enforced by a database trigger, not just the sign-in page.
- **Limits:** checkout, verify and ticket routes are rate limited per IP address, and CSV exports are safe to open in Excel.

## Deployment

Import the repo in Vercel, add the variables from `.env.example`, and run `supabase/apply_all.sql` in a new Supabase project. The email service has a Render blueprint in `render.yaml`. To host the panel on its own domain, import the repo twice and set `DEPLOY_TARGET` to `site` and `admin`.

## Docs

- [Setting it up](docs/GETTING-STARTED.md): every key, step by step, and a checklist before going live
- [Running it](docs/OPERATIONS.md): the admin panel, fest day, and fixes for common problems
- [Full reference](docs/SETUP.md): roles, live slots, payments and monitoring in detail
- [Confirmation emails](docs/EMAIL.md)

## Credits and third party assets

This site is built on top of a purchased/downloaded Webflow paper portfolio template. All Yuvenza copy, content, page layouts and the components under `components/` and `lib/` are our own work, but the following are not, and their licences still apply:

- `app/webflow.css`, the base stylesheet and layout classes inherited from the template.
- `public/vendor/paper-curtain.mjs` and its `ogl` dependency, a third party WebGL module. It is currently loaded but not relied on for any visible effect.
- `public/vendor/gsap.min.js` and `public/vendor/butter-slider.js`.
- The typefaces in `public/fonts/`: **Canopee**, **Editorial New** and **Domaine Display** are commercial fonts. Confirm you hold a webfont licence for each before shipping this publicly. UnifrakturMaguntia is available under the SIL Open Font License.

Please keep this section intact. It is what tells the next maintainer which parts of the repository we are not free to relicense.
