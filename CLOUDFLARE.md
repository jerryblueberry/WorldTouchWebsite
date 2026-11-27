# Cloudflare — World Touch Tour and Travels

Production host: **https://www.worldtouchtours.com**  
Apex `worldtouchtours.com` redirects to `www`.

This site is a **static Next.js export** (`output: "export"` → `out/`), served on **Cloudflare Workers Static Assets** (Worker name: `worldtouch`).

## Status (configured in account)

| Item | Value |
| --- | --- |
| Cloudflare account | Worldtouchtours@gmail.com's Account (`6527cc10d68ccc0db5361d5f54370741`) |
| Zone | `worldtouchtours.com` (`f207c98cb2360dc96691154c1c63607f`) — **pending** until nameservers update |
| Worker | `worldtouch` (tag `61487398e5e042f49c9136509b92d7b2`) |
| Preview URL | https://worldtouch.worldtouchtours.workers.dev |
| SSL | Full (strict), Always Use HTTPS on, min TLS 1.2 |
| Email destination | `worldtouchtours@gmail.com` (verified) |
| Email rules | Catch-all + `info@` / `contact@` / `hello@` → Gmail (activate after MX live) |

---

## 1. Point nameservers (you do this)

At your current registrar / hosting DNS panel, replace existing nameservers with Cloudflare’s:

```text
diana.ns.cloudflare.com
jim.ns.cloudflare.com
```

(Previous Cloudflare NS on this domain were `paislee` / `patrick` — use the pair above for **this** account.)

Propagation is usually minutes to a few hours. Zone status should become **Active** in the Cloudflare dashboard.

---

## 2. After the zone is Active

Run these once DNS is live (or ask the agent to run them via Cloudflare MCP).

### Custom domains (Worker)

Attach both hostnames to Worker `worldtouch`:

```bash
npx wrangler deploy
```

Then either add to `wrangler.jsonc`:

```jsonc
"routes": [
  { "pattern": "www.worldtouchtours.com", "custom_domain": true },
  { "pattern": "worldtouchtours.com", "custom_domain": true }
]
```

…and redeploy, **or** in the dashboard: Worker → **Settings** → **Domains & Routes** → **Custom Domain** for `www` and apex.

### Apex → www redirect

Dashboard: **Rules** → **Redirect Rules** → create:

- If hostname equals `worldtouchtours.com`
- Then dynamic redirect to `https://www.worldtouchtours.com${uri}` (301)

### Enable Email Routing MX

Dashboard: **Email** → **Email Routing** → enable for `worldtouchtours.com`  
(or `npx wrangler email routing enable worldtouchtours.com`)

Rules already forward:

- `*@worldtouchtours.com` (catch-all)
- `info@worldtouchtours.com`
- `contact@worldtouchtours.com`
- `hello@worldtouchtours.com`

→ `worldtouchtours@gmail.com`

### Email Sending (transactional, optional)

For form / notification mail from `@worldtouchtours.com`:

```bash
npx wrangler email sending enable worldtouchtours.com
npx wrangler email sending dns get worldtouchtours.com
```

---

## 3. Deploy from this repo

### Local / CLI

```bash
npm install
npm run deploy   # next build + wrangler deploy
```

Wrangler must be logged in as **worldtouchtours@gmail.com**:

```bash
npx wrangler login
npx wrangler whoami
```

### GitHub → Workers Builds (recommended)

1. Open [Workers & Pages](https://dash.cloudflare.com/6527cc10d68ccc0db5361d5f54370741/workers-and-pages).
2. Select Worker **worldtouch** → **Settings** → **Builds** → **Connect**.
3. Authorize the **Cloudflare Workers and Pages** GitHub App for `jerryblueberry/WorldTouchWebsite`.
4. Production branch: `main`  
   Build command: `npm run build`  
   Deploy command: `npx wrangler deploy`  
   Root directory: `/`

Every push to `main` rebuilds and deploys.

---

## 4. Best-practice checklist

- [x] Workers Static Assets (not legacy Pages for new static sites)
- [x] Canonical URL already `https://www.worldtouchtours.com` in `src/data/site.ts`
- [x] Trailing-slash HTML handling aligned with Next `trailingSlash: true`
- [x] Custom 404 via `not_found_handling: "404-page"`
- [x] Security headers in `public/_headers`
- [ ] Nameservers updated at registrar
- [ ] Custom domains attached
- [ ] Apex → www Redirect Rule
- [ ] Email Routing MX enabled
- [ ] Workers Builds connected to GitHub
- [ ] Optional: Email Sending for contact-form mail

---

## Useful links

- Worker: https://dash.cloudflare.com/6527cc10d68ccc0db5361d5f54370741/workers/services/view/worldtouch  
- Zone DNS: https://dash.cloudflare.com/6527cc10d68ccc0db5361d5f54370741/worldtouchtours.com  
- Live preview: https://worldtouch.worldtouchtours.workers.dev  
