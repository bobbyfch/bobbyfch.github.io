# Pocket Arcade

Platformer 25 level dan 26 game pendek buatan Bobby Fajar Christian. Main di browser pakai keyboard atau sentuh, tanpa akun dan tanpa install.

[![Main di browser](docs/readme/badge-play.svg)](https://bobbyfch.github.io/) · [Jalanin lokal](#jalanin-lokal)

## Gamenya

- **Bob's Adventure:** lari, lompat, cari jalan keluar lewat level yang terinspirasi sawah Ubud, Merapi, Raja Ampat, Kalimantan, dan Papua.
- **Rak A–Z:** mulai dari penerbangan pesawat Astro Dash sampai labirin Zephyr Zigzag. Tiap game punya adegan pixel-art dan palet sendiri. [Lihat katalognya di source](src/games/catalog.ts).

Di Bob's Adventure: **← / →** bergerak, **↑ / Space** lompat, **↓** turun menembus platform. Kontrol sentuh tampil di layar. Situs mengikuti tema dan preferensi reduced-motion perangkatmu.

## Status

Live. Target utama Cloudflare Workers Builds dari `main`; [mirror GitHub Pages](https://bobbyfch.github.io/) jadi cadangan yang tetap bisa dimainkan.

## Jalanin lokal

Butuh Node.js 24 dan npm.

```sh
npm ci
npm run dev
```

`npm run build` membuat build statis di `dist/`, `npm run preview` untuk mengujinya. Astro membangun situsnya; Phaser menangani game dan baru dimuat saat permainan dimulai.

## Struktur

- `src/games/` — game dan katalognya
- `src/` — halaman dan komponen Astro
- `public/` — aset statis
- `docs/` — catatan readme dan proyek
- `wrangler.jsonc` — Worker dan custom domain

Detail deploy ada di [wrangler.jsonc](wrangler.jsonc), aturan maintenance dan pengujian di [AGENTS.md](AGENTS.md).
