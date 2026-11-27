# WorldTouch

Static, SEO-optimized travel & tour website built with **Next.js**, **TypeScript**, **Tailwind CSS**, and **shadcn/ui**.

## Stack

- Next.js App Router with `output: "export"` (fully static HTML)
- Tailwind CSS v4 + shadcn/ui
- Metadata, Open Graph, `sitemap.xml`, `robots.txt`, and JSON-LD

## Getting started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Static build

```bash
npm run build
```

Static files are emitted to the `out/` directory and deployed to **Cloudflare Workers Static Assets**.

```bash
npm run deploy   # next build + wrangler deploy
```

Preview: https://worldtouch.worldtouchtours.workers.dev  
Production (after DNS): https://www.worldtouchtours.com  

See [CLOUDFLARE.md](./CLOUDFLARE.md) for nameservers, email routing, and GitHub builds.

## Site content

Edit tour and destination copy in:

- `src/data/tours.ts`
- `src/data/destinations.ts`
- `src/data/site.ts` (brand, contact, canonical URL)
