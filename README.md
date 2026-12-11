# THE PRIME BAZAR website

Public business website for THE PRIME BAZAR, operated by PRIME COMMERCE. Built with Astro and deployed as a Cloudflare Worker using the existing Wrangler configuration.

## Local development

Requires Node.js 22 or later.

```sh
npm install
npm run dev
```

## Build and preview

```sh
npm run build
npm run preview
```

The production build is emitted to `dist/`. The existing Cloudflare Worker entry point and assets binding are configured in `wrangler.json`.

## Deploy

Authenticate Wrangler with the Cloudflare account that owns the existing Worker, then run:

```sh
npm run deploy
```

This deploys using the existing Worker name, compatibility settings, and assets configuration. Keep the existing `www.theprimebazar.in` custom domain attached in Cloudflare. Root-domain redirects and DNS are managed in Cloudflare and are not configured by this application.

The contact form prepares a message in the visitor's email application; it does not send or store form data on a server. Product ordering and payments are not configured on this site.
