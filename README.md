<p align="center"><img src="venueiq-logo.png" alt="VenueIQ logo" width="160" /></p>

# VenueIQ Venue Intelligence

Multi-tenant venue intelligence platform built for **2nyt Entertainment**, a club in Wisconsin, US.

TypeScript · React (Vite) · Node.js · PostgreSQL (Supabase)

## What it does

Venue operations involve multiple tenants, staff devices, and sessions that need to stay isolated and accountable. This platform provides the application layer for that: authenticated access, tenant-scoped data, and visibility into which devices and sessions are active.

## Key features

- **Multi-tenant management** — tenant isolation so each venue's data and access stay separate
- **Authentication** — Supabase Auth-backed sign-in and protected routes
- **Device fingerprinting** — identify and recognise devices accessing the platform
- **Cross-device session management** — track and manage sessions across devices
- **PostgreSQL data layer** — relational schema on Supabase, with Row Level Security as the access boundary

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | TypeScript |
| Frontend | React, Vite, Tailwind CSS, shadcn-ui |
| Backend / data | Node.js, PostgreSQL (Supabase) |
| Auth | Supabase Auth |

## Getting started

```bash
git clone https://github.com/AetherLapse/2nyt-venue-intelligence.git
cd 2nyt-venue-intelligence
npm install
cp .env.example .env
npm run dev
```

Fill in `.env` with your own Supabase project values:

```bash
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_DEMO_EMAIL=
VITE_DEMO_PASSWORD=
```

> Only the anon/publishable key belongs in a `VITE_` variable — anything prefixed with `VITE_` is bundled into the browser build. Never put a Supabase `service_role` / secret key in frontend env vars; it bypasses Row Level Security and must stay server-side only.

## Project structure

```
src/        React application (components, pages, hooks)
supabase/   Database migrations, config, and edge functions
public/     Static assets
```

## Author

**Vinayak Raj** — Full Stack Developer / Software Engineer
[LinkedIn](https://www.linkedin.com/in/vinayak-raj-dev/) · [SeekIT Cloud](https://seekitcloud.in)
