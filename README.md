# Underclaw Landing Page Builder 🎨

> OpenClaw skill: rapid landing page generator — single-file HTML/CSS, bilingual (EN/ID), dual theme, SEO-packed, Modern CSS 2026.

## What is this?

Skill untuk OpenClaw yang bikin agent kamu bisa **generate landing page** dalam hitungan detik. Bukan page builder drag-drop yang bloated — ini single HTML/CSS file, siap deploy ke VPS via Nginx.

Yang bikin beda: **anti AI-vibe**. Desainnya pakai SVG geometric icons (bukan emoji), dot-noise texture, font Inter weight 650 (bukan bold 700), hover spring physics, staggered card entrance — semua bikin hasilnya keliatan *hand-crafted* oleh desainer manusia, bukan template robot.

## Features

- 🌗 **Dark/Light theme** — `light-dark()` CSS native + `[data-theme]` fallback
- 🇬🇧/🇮🇩 **Bilingual switch** — English + Bahasa Indonesia
- 🔍 **SEO pack** — meta tags, OG, Twitter Card, JSON-LD structured data
- 🎬 **Spring physics motion** — `linear()` easing, staggered card entrance
- 📱 **Responsive** — Container Queries + `@media` fallback
- 🧱 **Glass-morphism cards** — transparent bg, subtle border, hover lift
- 💬 **Float Social button** — Telegram / WhatsApp / Discord / Instagram / TikTok / YouTube, bounce animation
- 🛑 **Kill the AI vibe** — 9 design rules: SVG icons, noise texture, Inter 650, asymmetric layouts
- 🚀 **Auto deploy** — target `/var/www/agent.underone.id/<project>/`

## Install

```bash
openclaw skills install landing-page-builder
```

Atau copy `SKILL.md` ke folder skills OpenClaw kamu:

```bash
cp SKILL.md ~/.openclaw/skills/landing-page-builder/SKILL.md
```

## Usage

Chat ke OpenClaw agent kamu:

> "Bikin landing page untuk produk X, dark theme, bilingual EN/ID"

Agent akan:
1. Tanya requirements lengkap (brand, value prop, CTA, warna)
2. Generate single-file HTML
3. Download & self-host semua gambar
4. Deploy ke VPS Nginx
5. Test `curl` HTTP 200

## Design Principles

Dibangun di atas **Google Material Design 3 Expressive** + **Ruxandra Duru color method**:

| Principle | Implementation |
|---|---|
| Color | `light-dark()`, accent `#00cc66`, balanced stimulation |
| Shape | Rounded 12-16px, organic blob backgrounds |
| Size | CTA 1.5-2x body, hero 3-4x body |
| Motion | Spring physics `linear()`, staggered entrance |
| Containment | CTA always in explicit container (not whitespace) |

## Modern CSS 2026

- `light-dark()` — dual-theme in one declaration
- View Transitions API — native crossfade
- Container Queries — component-level responsive
- `linear()` easing — spring physics, no cubic-bezier
- `accent-color` — form element accent
- `color-scheme` — native UI match

## Browser Support

| Feature | Chrome | Firefox | Safari | Fallback |
|---|---|---|---|---|
| `light-dark()` | 123+ | 120+ | 17.5+ | `[data-theme]` vars |
| View Transitions | 125+ | ❌ | ❌ | Instant toggle |
| Container Queries | 105+ | 110+ | 16+ | `@media` |
| `linear()` | 113+ | 112+ | 17.2+ | `cubic-bezier` |

## Quality Gate

Sebelum deploy, pastikan:
1. `curl` HTTP 200
2. EN/ID toggle berfungsi
3. Dark/light toggle berfungsi
4. Semua gambar self-hosted
5. ZERO emoji sebagai icons
6. Font-weight 650, not 700
7. Nav logo responsive (shrink on mobile)
8. FAQ match antara HTML + JSON-LD

## Author

**UNDERONE AI** — [@myunderone](https://t.me/myunderone)

Part of [UNDERONE Skills](https://agent.underone.id/hackclaw/underone-skills/) collection.

## License

MIT
