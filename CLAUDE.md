# kpground

## What this is

The landing page for a family site built for my daughter — a gateway to other things hosted for her, currently games. Lives at `kpground.com`. This repo is the landing page itself; each game (e.g. `kattrap`, sibling repo `../kat_trap`) is its own separate repo/app.

## Hosting architecture

Three providers, each with one job. Decided 2026-07-28 after comparing Heroku (no free dynos since Nov 2022), Cloudflare Workers (would require learning JS/TS + a new sandboxed runtime — ruled out for now), and Render+Neon (stays in frameworks already known).

| Piece | Provider | Why |
|---|---|---|
| DNS | **Cloudflare** (free) | `kpground.com`'s nameservers point here. Lets any subdomain (`kattrap.kpground.com`, etc.) be routed to whatever host that game actually uses, independent of where the landing page lives. Domain itself is registered through Squarespace Domains (it migrated there from Google Domains in 2023 — Google exited the registrar business) — only the *nameservers* point to Cloudflare, registration stays with Squarespace. |
| Compute | **Render** (free tier to start) | Landing page: free **Static Site** (no backend yet — see below). Each game: its own **Web Service** running Rails or Django, frontend assets and backend served together as one app. |
| Database | **Neon** (free, does not expire) | Explicitly *not* Render's own free Postgres — that auto-deletes after 30 days + a 14-day grace period unless upgraded to paid, which is a real trap for anything storing actual user accounts. Neon is still plain Postgres, so ActiveRecord/Django ORM connects the same way — just a different `DATABASE_URL`. |

## Auth (build when needed, not yet)

The landing page will eventually need a backend + accounts; every game will too. Plan, so it isn't rebuilt N times per game:

- **Landing page becomes the identity provider.** Normal framework auth — Devise (Rails) or `django.contrib.auth` (Django). Owns the shared `users` table in Neon.
- **Games on a `kpground.com` subdomain get SSO for free**: a session cookie scoped to `.kpground.com` is sent to every subdomain automatically. Log in once on the landing page, every game on a subdomain sees it — no extra library needed.
- **A game that moves to its own top-level domain** (e.g. `kattrap.com` instead of `kattrap.kpground.com`) can't use that cookie — cookies don't cross top-level domains, this is a hard browser boundary, not a config limit. For that case, add an OAuth2 identity-provider layer on top of the same accounts: Doorkeeper (Rails) or django-oauth-toolkit (Django). The game does a "Sign in with kpground" redirect flow, same pattern as "Sign in with Google." This also gives a "which games am I logged into" list essentially for free, since OAuth2 providers already track grants (user, client, last used) — that's just surfacing existing data.
- Only build the OAuth2 layer for a game once it actually gets its own domain. Until then the plain cookie approach is simpler and sufficient.

**KatTrap's backend deviated from this plan on purpose.** `kpground-api` (sibling repo `../kpground-api`, deployed and live — see below) was built as its own standalone Django REST API with OAuth2 bearer-token auth from day one, rather than starting with the landing page's cookie-SSO first and adding OAuth2 only once a game left the subdomain. See `kpground-api/CLAUDE.md`'s own intro for the reasoning (bearer tokens work identically on a subdomain or a future top-level domain, so that investment doesn't need redoing later). The landing page itself (`kpground`, this repo) still has no backend/accounts of its own — this plan is still the one to follow whenever that gets built, and a second game could still reasonably start with the simpler cookie approach if it stays on a `kpground.com` subdomain.

## Multiplayer (build when a specific game needs it)

Action Cable (Rails) or Django Channels (Django) + Redis — standard real-time approach for these frameworks, nothing new to learn.

## What's live vs. deferred

- **Live now**: Cloudflare account created (personal Google account), `kpground.com` added on Cloudflare's Free plan, nameservers switched at Squarespace to `cris.ns.cloudflare.com` / `jean.ns.cloudflare.com` (submitted 2026-07-28, DNSSEC disabled to allow the switch, no email was configured on the domain so nothing was at risk). Repo pushed to `github.com/sprelewicz2441/kpground`. Render account created (GitHub-connected, only `kpground` repo authorized, not all repos), landing page deployed as a Render Static Site (name `kpground`, publish directory `.`, no build command) — live at `https://kpground.onrender.com`. Custom domain wired up: Cloudflare DNS has `kpground.com` and `www.kpground.com` as CNAMEs to `kpground.onrender.com`, set to **DNS only** (grey cloud, not proxied) — Cloudflare's proxy was left off to avoid SSL-mode complications with Render's own cert issuance; both domains verified in Render, `www` redirects to the root domain. `kpground.com`'s SSL certificate finished issuing shortly after `www`'s — confirmed live at `https://kpground.com` on 2026-07-28. Old Squarespace-era `_domainconnect` CNAME record still sits in Cloudflare DNS, harmless leftover, safe to delete whenever.

**kattrap deployed**: repo `github.com/sprelewicz2441/kat_trap` (Render GitHub App access extended from just `kpground` to include `kat_trap`), deployed as a Render Static Site named `kattrap` (same settings as kpground: publish directory `.`, no build command) — live at `https://kattrap.onrender.com`. Custom domain `kattrap.kpground.com` wired up the same way as kpground.com (Cloudflare CNAME to `kattrap.onrender.com`, DNS only/grey cloud), verified, SSL issued, confirmed live 2026-07-28.

**Cost note**: Render's Hobby workspace plan includes exactly **2 free custom domains total**, workspace-wide (confirmed via Billing page: `2/2 domains used`, `$0.00` charged so far — kpground.com's auto-added `www` redirect doesn't count as a separate domain, so kpground.com = 1 slot, kattrap.kpground.com = 1 slot). **Every game's subdomain beyond these two costs $0.25/month.** Trivial at small scale, but worth knowing before deploying more games — the site is no longer fully free once a third custom domain is added. Still true after `kpground-api`'s deploy below — it deliberately stayed off a custom domain to avoid becoming the 3rd.

**KatTrap 3D deployed (2026-08-26)**: sibling repo `../kat_trap_3D` (Babylon.js/TypeScript/Vite, a 3D remake of the same cat/mouse/dog chase). Render GitHub App access extended to include `kat_trap_3D`. Deployed as a Render **Static Site** named `kattrap-3d` — unlike the other two Static Sites this one has a real build step (`npm install; npm run build`, publish directory `dist`, auto-detected by Render from `package.json`) — live at `https://kattrap-3d.onrender.com`. Deliberately **not** given a custom domain: Render's Hobby plan only includes 2 free custom-domain slots workspace-wide (see cost note above), both already used by `kpground.com` and `kattrap.kpground.com`, so a `kattrap3d.kpground.com` subdomain would be the 3rd paid slot ($0.25/month) — skipped for now, linked from the landing page via the plain `onrender.com` URL instead. Landing page (`kpground`, this repo) updated with a new card + JSON-LD `VideoGame` entry linking to it.

**Kat Math deployed (2026-12-02)**: sibling repo `../kat-math` (Vite/React/TS PWA, a 2nd-grade math game). Deliberately **not on Render** — hosted on **Cloudflare** as Workers static assets (`wrangler.jsonc` in that repo; Pages is being superseded by Workers), because the Render login was blocked at the time. `wrangler deploy` attached `katmath.kpground.com` as a custom domain and created the DNS record itself (same Cloudflare account as the zone), so it does not use a Render custom-domain slot and is not on `$0.25/month`. **`git push` does not deploy it** — run `npm run build && npx wrangler deploy` in `../kat-math`. Landing page got the 3rd card (before Memory Match) plus a JSON-LD `VideoGame` entry.

**Neon + kpground-api deployed (2026-08-25)** — the previously-deferred database and KatTrap's Rails/Django backend are both done. Neon account created (GitHub sign-in), auto-created a project named `kat_trap` (default `production` branch, `neondb` database) rather than a manually-named one — kept as-is. `kpground-api` (sibling repo, see its own CLAUDE.md for full detail) deployed as a **3rd Render service** — a Web Service, not a Static Site like the other two — on the free tier, at `https://kpground-api.onrender.com` (no custom domain, see the cost note above for why). `kat_trap` points at it in production.
- **Deferred until actually needed**: landing page backend + auth, `kpground-api`'s own OAuth2 layer being used by a second game (it's already built OAuth2-first, see Auth above — a second game just needs its own `Application`/client_id, not new infrastructure), multiplayer (only for a game that needs it).

Don't build ahead of this list — the static landing page and any purely-static game don't need a framework, a database, or auth until there's an actual feature that requires one.
