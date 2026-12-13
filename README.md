# Pocket Arcade

[![Play in browser](docs/readme/badge-play.svg)](https://arcade.limaraya.com/)

[GitHub Pages mirror](https://bobbyfch.github.io/) · [Run locally](#run-locally)

A browser arcade by Bobby Fajar Christian. Play with a keyboard or touch controls; no account or installation needed.

- **Bob’s Adventure:** 25 platforming levels inspired by Ubud’s rice terraces, Merapi, Raja Ampat, Kalimantan, and Papua.
- **A–Z shelf:** 26 short games, from Astro Dash’s starship flight to Zephyr Zigzag’s maze run. [See the full catalogue in source](src/games/catalog.ts).

Each game has its own pixel-art scene and palette. The site follows your device’s theme on first visit and honors reduced-motion preferences.

## Run locally

Requires Node.js 24 and npm. Astro builds the site; Phaser 4 handles 2D games and loads when you start playing. TypeScript and Tailwind support the site; use Phaser or lightweight Canvas for new 2D games, not a new framework by default. Test keyboard, touch, restart, pause and reduced motion.

```sh
npm ci
npm run dev
```

Run `npm run build` to generate `dist/`, then `npm run preview` to try that build locally.

## Deployment

Cloudflare Workers Builds deploys `main` from the repository root. Build with `npm run build`, then deploy with `npx wrangler deploy`. [wrangler.jsonc](wrangler.jsonc) defines the Worker, static assets, and custom domain. The GitHub Pages mirror remains a fallback; Cloudflare Workers Builds is the primary deployment. Do not introduce another production publisher.
