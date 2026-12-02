---
title: Common Environments
author: Ivan Willig
date: 2026-12-02
description: The common platform's environments, their hosts, and how code reaches each one.
---

# The three environments

| Environment | App host                  | API host                    |
| ----------- | ------------------------- | --------------------------- |
| Staging     | `app-dev.oneproject.tech` | `api-dev.oneproject.tech`   |
| Production  | `common.oneproject.org`   | `api-common.oneproject.org` |
| Local       | `localhost:3100`          | `localhost:3101`            |

`packages/core/src/config.ts` derives these hosts.

# How code reaches each environment

- Every pull request gets a Vercel preview deployment (`app` and `api` projects).
- A merge into `dev` deploys to staging.
- A release pull request (`dev` → `main`, the `/release` flow) deploys to production.
- CI applies database migrations. Never run `pnpm w:db migrate` locally.

# Twilio webhooks

Twilio posts to the API host, not the app host. The Console URL must match
exactly: no trailing slash, no query string.

| Environment | Inbound webhook                                                        |
| ----------- | ---------------------------------------------------------------------- |
| Staging     | `https://api-dev.oneproject.tech/api/v1/notifications/twilio/inbound`  |
| Production  | `https://api-common.oneproject.org/api/v1/notifications/twilio/inbound` |

PR previews receive no Twilio traffic. Test SMS flows on staging after a
merge to `dev`. Source: `docs/twilio-configuration.md` in `common`.

# Local port layout

One prefix per stack. The default prefix is `31`.

| Service                      | Port                 |
| ---------------------------- | -------------------- |
| App (Next.js)                | 3100 (shared server) |
| API (tRPC)                   | 3101                 |
| Supabase API / DB / Studio   | 3121 / 3122 / 3123   |
| Mailpit (dev emails, OTPs)   | 3124                 |

- Test Supabase (Vitest integration): ports `553xx`, started with `pnpm test:supabase:start`.
- E2E Supabase (Playwright, a11y baseline): ports `563xx`, started with `pnpm w:e2e supabase:setup`.
- A second full stack: `PORT_PREFIX=40 pnpm docker:dev` serves the app on `:4000`.

# Rules that bite

- Never start, restart, or kill the dev server on `:3100`. Other agents share it.
- `.env.local` holds personal secrets. `.env.docker` is tracked and holds safe defaults only.
- The docker stack applies migrations at boot. Restart it after a new migration.
