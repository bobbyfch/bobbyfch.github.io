# Pocket Arcade

**A 25-level platformer and 26 short games by Bobby Fajar Christian.** Play in your browser with keyboard or touch. No account or installation.

[![Play in browser](docs/readme/badge-play.svg)](https://bobbyfch.github.io/) · [Run locally](#run-locally)

## Pick a game

- **Bob’s Adventure:** Run, jump and find the exit through levels inspired by Ubud’s rice terraces, Merapi, Raja Ampat, Kalimantan and Papua.
- **A–Z shelf:** Start with Astro Dash’s starship flight or finish the alphabet with Zephyr Zigzag’s maze. Each game has its own pixel-art scene and palette. [Browse the catalogue in source](src/games/catalog.ts).

For Bob’s Adventure, use **← / →** to move, **↑ / Space** to jump and **↓** to drop through. Touch controls are on-screen. The site respects your theme and reduced-motion preferences.

## Run locally

Requires Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Run `npm run build` for the static build in `dist/`, then `npm run preview` to test it. Astro builds the site; Phaser handles the games and loads when play starts.

## Deployment

The primary target is Cloudflare Workers Builds on `main`; the [GitHub Pages mirror](https://bobbyfch.github.io/) is the playable fallback. See [wrangler.jsonc](wrangler.jsonc) for the Worker and custom domain, and [AGENTS.md](AGENTS.md) for maintenance and testing.
