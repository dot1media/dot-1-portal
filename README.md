# Dot One Media - Client Portal

The client portal behind **portal.dot1.media**. It replaces the old Acuity and
Assembly setup with one custom app: clients book sessions, approve quotes, pay
invoices, sign releases, and review their photos and video in one place, and the
studio runs the business side from the same system.

Built with Next.js (App Router) on Vercel, backed by Neon Postgres, and part of
the Dot One Media suite (shared sign-in, shared conventions).

## What it does

- **Booking and quotes** - session requests, quotes, and quote PDFs.
- **Invoices and payments** - invoices with PDF receipts; pluggable payment
  provider (Stripe, PayPal, or Square via `PAYMENT_PROVIDER`).
- **Releases** - model-release and service-agreement e-signing (`pdf-lib`).
- **Media review and galleries** - in-portal video review and photo galleries on
  Cloudflare R2, replacing Frame.io and CloudSpot.
- **Referrals, push, licensing** - referral credits, web-push notifications
  (VAPID), and signed licenses.

## Stack

Next.js · React · Neon Postgres · Vercel Blob + AWS S3 SDK (Cloudflare R2) ·
`pdf-lib` · `sharp` · `web-push` · `lucide-react`.

## Local development

```bash
npm install
cp .env.example .env.local   # then fill in the values
npm run dev                  # http://localhost:3000
```

Other scripts: `npm run build`, `npm run start`, `npm run lint`,
`npm run verify` (pre-release checks), and `npm run release` (patch; also
`release:minor`, `release:major`).

## Configuration

All environment variables are documented in [`.env.example`](./.env.example).
In production they are set in the Vercel project. `SESSION_SECRET` must match the
other suite apps so one sign-in carries across portal, assets, and editorial.

## Deploy

Hosted on Vercel; a push to `main` deploys. See the ecosystem note below.

## In the Dot One Media ecosystem

This repository is one of six that make up the Dot One Media suite. They are
separate Next.js / Expo apps that share conventions, a signed `dot1_admin`
session cookie on `.dot1.media`, and Neon Postgres. Each deploys to Vercel on a
push to `main`.

| Repository | What it is | Lives at |
|---|---|---|
| `dot-1-site` | Dot One Media marketing site (static) | dot1.media |
| `dot-1-portal` | Client portal - bookings, quotes, invoices, media review | portal.dot1.media |
| `dot-1-assets` | Equipment and software inventory / lifecycle tracking | assets.dot1.media |
| `dot-1-editorial` | Discernt newsroom - report, verify, score, publish | editorial.dot1.media |
| `dot-1-news` | Discernt app (iOS / Android / web) + Hono/tRPC backend | App Store / Expo |
| `dot-1-news-site` | Discernt public news website | discernt.dot1.media |

Commits that trigger a deploy are authored as `contact@dot1.media`.
