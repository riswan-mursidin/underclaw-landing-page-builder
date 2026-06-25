---
name: "landing-page-builder"
description: "Google Design + kill AI vibe: SVG icons, noise texture, Inter 650, asymmetric cards, responsive nav, multi-platform float button, hand-crafted feel"
---

# Landing Page Builder

Rapid landing page builder untuk OpenClaw — single-file HTML/CSS, bilingual (EN/ID), dual theme (dark/light), SEO-packed, siap deploy ke Nginx. Powered by Modern CSS 2026 + Google Design principles.

## When to Use

- User minta bikin landing page / sales page / microsite
- User sebut "mirip sekolahtrading.id" atau dark theme aesthetic
- User butuh bilingual page (EN + ID) dengan toggle
- User minta page dengan SEO meta lengkap + structured data
- User minta hosting di VPS sendiri (Nginx)

## Workflow

### 1. Gather Requirements
Tanya user minimal:
- Nama brand / produk
- Value proposition utama (1 kalimat)
- CTA (link dan teks)
- Apa perlu bilingual? (default: ya)
- Referensi style / warna (default: dark green `#00cc66`)

### 2. Generate Single-File HTML
Gunakan template structure ini:

```
<!DOCTYPE html>
<html lang="en" style="color-scheme: dark">
<head>
  <meta name="color-scheme" content="dark light">
  <meta name="view-transition" content="same-origin">
  ...
</head>
<body>
  <nav>Logo + Lang Switch (bendera) + Theme Toggle + CTA</nav>
  <div id="lang-en">...</div>
  <div id="lang-id" style="display:none">...</div>
  <footer>...</footer>
  <float social button (TG/WA/Discord/IG)>
  <script>setLang + toggleTheme + FAQ toggle + floatButton</script>
</body>
</html>
```

### 3. Key Features to Include

**Core:**
- **Dual theme:** `light-dark()` CSS function + `[data-theme]` fallback untuk browser older
- **Bilingual:** Two `<div>` blocks (`#lang-en` / `#lang-id`), toggled by `setLang()`
- **Language flags:** 🇬🇧 / 🇮🇩 buttons with active state
- **Theme toggle:** 🌙 / ☀️ icon, localStorage persistence
- **SEO pack:** Title | description | keywords | robots | hreflang | OG tags | Twitter Card
- **Structured data:** FAQPage + Organization + BreadcrumbList + optional HowTo
- **Sections:** Hero → Steps → Value Prop → Features → About → FAQ → CTA
- **Float Social button:** bottom-right, bounce animation — Telegram / WhatsApp / Discord / Instagram / custom
- **Glass-morphism cards:** transparent bg with subtle border, hover highlight
- **Responsive:** works on mobile/tablet/desktop

**Modern CSS 2026:**
- **`color-scheme`:** `<meta name="color-scheme" content="dark light">` + CSS property — tells browser native UI (scrollbars, form controls) to match current theme
- **`light-dark()`:** Native CSS function to define both colors in ONE declaration: `color: light-dark(#333, #fff)` — no more verbose `:root`/`[data-theme]` variable blocks (with fallback)
- **View Transitions API:** `document.startViewTransition()` for smooth crossfade when toggling dark/light or switching language blocks — zero library, native browser API
- **Container Queries:** `@container` for component-level responsive behavior instead of viewport-only `@media` — cards adapt to their parent width regardless of screen size
- **`accent-color`:** Set form element accent to brand green: `accent-color: var(--accent)`

### 4. Float Social Button — Multi-Platform

**Default: Telegram**, tapi support WhatsApp, Discord, Instagram, TikTok, YouTube, atau platform custom.

Tanya user: "CTA float button pakai channel apa?"

#### Platform Options

| Platform | Icon | URL Format | Warna Default |
|---|---|---|---|
| **Telegram** | SVG paper-plane | `https://t.me/<username>` | `#0088cc` |
| **WhatsApp** | SVG bubble + phone | `https://wa.me/<628xxxxx>` | `#25D366` |
| **Discord** | SVG controller | `https://discord.gg/<invite>` | `#5865F2` |
| **Instagram** | SVG camera | `https://instagram.com/<user>` | `#E4405F` |
| **TikTok** | SVG music-note | `https://tiktok.com/@<user>` | `#000000` |
| **YouTube** | SVG play | `https://youtube.com/@<channel>` | `#FF0000` |
| **Custom** | SVG globe/link | URL bebas | Sesuai brand user |

#### HTML Structure

```html
<!-- Float button — single element, multi-platform via CSS variables -->
<a href="https://t.me/myunderone" class="float-cta" target="_blank" rel="noopener" aria-label="Chat on Telegram">
  <!-- SVG icon — swap per platform -->
  <svg viewBox="0 0 24 24" class="float-icon">
    <!-- Telegram (default) -->
    <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/>
  </svg>
  <span class="float-label">Chat Now</span>
</a>
```

#### SVG Icons per Platform (inline, no external deps)

```html
<!-- Telegram -->
<svg viewBox="0 0 24 24"><path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/></svg>

<!-- WhatsApp -->
<svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0 0 12.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 0 0 5.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 0 0-3.48-8.413"/></svg>

<!-- Discord -->
<svg viewBox="0 0 24 24"><path d="M20.317 4.37a19.791 19.791 0 0 0-4.885-1.515.074.074 0 0 0-.079.037c-.21.375-.444.864-.608 1.25a18.27 18.27 0 0 0-5.487 0 12.64 12.64 0 0 0-.617-1.25.077.077 0 0 0-.079-.037A19.736 19.736 0 0 0 3.677 4.37a.07.07 0 0 0-.032.027C.533 9.046-.32 13.58.099 18.057a.082.082 0 0 0 .031.057 19.9 19.9 0 0 0 5.993 3.03.078.078 0 0 0 .084-.028c.462-.63.874-1.295 1.226-1.994a.076.076 0 0 0-.041-.106 13.107 13.107 0 0 1-1.872-.892.077.077 0 0 1-.008-.128 10.2 10.2 0 0 0 .372-.292.074.074 0 0 1 .077-.01c3.928 1.793 8.18 1.793 12.062 0a.074.074 0 0 1 .078.01c.12.098.246.198.373.292a.077.077 0 0 1-.006.127 12.299 12.299 0 0 1-1.873.892.077.077 0 0 0-.041.107c.36.698.772 1.362 1.225 1.993a.076.076 0 0 0 .084.028 19.839 19.839 0 0 0 6.002-3.03.077.077 0 0 0 .032-.054c.5-5.177-.838-9.674-3.549-13.66a.061.061 0 0 0-.031-.03zM8.02 15.33c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.956-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.956 2.418-2.157 2.418zm7.975 0c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.955-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.946 2.418-2.157 2.418z"/></svg>

<!-- Instagram -->
<svg viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zM12 0C8.741 0 8.333.014 7.053.072 2.695.272.273 2.69.073 7.052.014 8.333 0 8.741 0 12c0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98C8.333 23.986 8.741 24 12 24c3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98C15.668.014 15.259 0 12 0zm0 5.838a6.162 6.162 0 1 0 0 12.324 6.162 6.162 0 0 0 0-12.324zM12 16a4 4 0 1 1 0-8 4 4 0 0 1 0 8zm6.406-11.845a1.44 1.44 0 1 0 0 2.881 1.44 1.44 0 0 0 0-2.881z"/></svg>

<!-- TikTok -->
<svg viewBox="0 0 24 24"><path d="M12.525.02c1.31-.02 2.61-.01 3.91-.02.08 1.53.63 3.09 1.75 4.17 1.12 1.11 2.7 1.62 4.24 1.79v4.03c-1.44-.05-2.89-.35-4.2-.97-.57-.26-1.1-.59-1.62-.93-.01 2.92.01 5.84-.02 8.75-.08 1.4-.54 2.79-1.35 3.94-1.31 1.92-3.58 3.17-5.91 3.21-1.43.08-2.86-.31-4.08-1.03-2.02-1.19-3.44-3.37-3.65-5.71-.02-.5-.03-1-.01-1.49.18-1.9 1.12-3.72 2.58-4.96 1.66-1.44 3.98-2.13 6.15-1.72.02 1.48-.04 2.96-.04 4.44-.99-.32-2.15-.23-3.02.37-.63.41-1.11 1.04-1.36 1.75-.21.51-.15 1.07-.14 1.61.24 1.64 1.82 3.02 3.5 2.87 1.12-.01 2.19-.66 2.77-1.61.19-.33.4-.67.41-1.06.1-1.79.06-3.57.07-5.36.01-4.03-.01-8.05.02-12.07z"/></svg>

<!-- YouTube -->
<svg viewBox="0 0 24 24"><path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>
```

#### CSS — Per-Platform Warna

```css
.float-cta {
  position: fixed;
  bottom: 28px;
  right: 28px;
  z-index: 9999;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 14px 24px;
  background: var(--float-bg, #0088cc);
  color: #fff;
  border-radius: 50px;
  font-weight: 600;
  text-decoration: none;
  box-shadow: 0 4px 20px var(--float-glow, rgba(0,136,204,0.4));
  transition: all 0.4s var(--spring-expressive);
  animation: floatBounce 2.4s var(--spring-expressive) infinite;
}
.float-cta:hover {
  transform: translateY(-4px) scale(1.04);
  box-shadow: 0 8px 32px var(--float-glow, rgba(0,136,204,0.55));
}
.float-cta .float-icon {
  width: 24px;
  height: 24px;
  fill: currentColor;
  flex-shrink: 0;
}
.float-label {
  white-space: nowrap;
}

/* Responsive: hide label on small screens, circle only */
@media (max-width: 480px) {
  .float-cta {
    padding: 14px;
    border-radius: 50%;
    bottom: 20px;
    right: 20px;
  }
  .float-label { display: none; }
}

@keyframes floatBounce {
  0%, 100% { box-shadow: 0 4px 20px var(--float-glow, rgba(0,136,204,0.4)); }
  50% { box-shadow: 0 8px 32px var(--float-glow, rgba(0,136,204,0.6)); }
}
```

**Decision tree saat user minta float button:**
1. **User sebut platform spesifik?** → Pakai itu
2. **User gak sebut?** → Tanya: "Float button-nya pakai Telegram atau WhatsApp?"
3. **User gak peduli?** → Default Telegram (paling umum untuk bisnis Indo)
4. **User mau dua platform?** → Bisa — stacked vertical (max 2)

#### Multi-Button Variant (max 2 platform)

```html
<div class="float-stack">
  <a href="https://t.me/myunderone" class="float-cta tg" target="_blank" aria-label="Chat on Telegram">
    <svg viewBox="0 0 24 24" class="float-icon"><path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/></svg>
  </a>
  <a href="https://wa.me/6285119551741" class="float-cta wa" target="_blank" aria-label="Chat on WhatsApp">
    <svg viewBox="0 0 24 24" class="float-icon"><path d="M17.472 14.382c..."/></svg>
  </a>
</div>
```

```css
.float-stack {
  position: fixed;
  bottom: 28px;
  right: 28px;
  z-index: 9999;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.float-stack .float-cta {
  position: static;
  animation: none;
  width: 52px;
  height: 52px;
  padding: 0;
  border-radius: 50%;
  justify-content: center;
}
.float-stack .float-cta:nth-child(2) {
  animation: floatBounce 2.4s var(--spring-expressive) infinite;
}
.float-stack .float-cta:hover {
  width: auto;
  border-radius: 50px;
  padding: 14px 24px;
}
.float-stack .float-cta:hover .float-label { display: inline; }
/* Platform colors */
.float-cta.tg  { --float-bg: #0088cc; --float-glow: rgba(0,136,204,0.4); }
.float-cta.wa  { --float-bg: #25D366; --float-glow: rgba(37,211,102,0.4); }
.float-cta.dc  { --float-bg: #5865F2; --float-glow: rgba(88,101,242,0.4); }
.float-cta.ig  { --float-bg: #E4405F; --float-glow: rgba(228,64,95,0.4); }
.float-cta.tt  { --float-bg: #000000; --float-glow: rgba(0,0,0,0.3); }
.float-cta.yt  { --float-bg: #FF0000; --float-glow: rgba(255,0,0,0.4); }
```

### 5. Image Handling
- **Download & self-host.** Jangan hotlink dari sumber eksternal.
- Simpan di `img/` folder (subfolder dari HTML location)
- Format: JPG for photos, SVG for logos/icons
- Jika user kirim gambar via chat → `cp` ke folder img

### 5. Deploy
- Target: `/var/www/agent.underone.id/<project>/index.html`
- Images: `/var/www/agent.underone.id/<project>/img/`
- URL: `https://agent.underone.id/<project>/`
- Test: `curl -s -o /dev/null -w "HTTP %{http_code}" https://agent.underone.id/<project>/`
- Tambahkan `robots.txt` + `sitemap.xml` jika project butuh SEO indexing

---

## 🛑 Kill the AI Vibe — Hand-Crafted Design Rules (CRITICAL)

Landing page yang terlihat "AI-generated" punya ciri khas: terlalu simetris, terlalu sempurna, terlalu repetitif. Ini anti-pattern yang harus dihindari.

### Rule 1: NO EMOJI as Icons — Use SVG Geometric Shapes

❌ **AI vibe (never):** `🔥`, `💱`, `🥇`, `⚡`, `📈`, `💎` as section icons
✅ **Human vibe (always):** Custom SVG inline icons — geometric, minimal stroke

```html
<!-- ✅ Tiny SVG geometric icons, 24x24 viewBox -->
<div class="icon-geo">
  <svg viewBox="0 0 24 24">
    <polygon points="12,2 15,9 22,9 16,14 18,21 12,17 6,21 8,14 2,9 9,9"/>
  </svg>
</div>
```

Icon shapes untuk tiap konteks:
- Trading/Forex: star, nodes, chart-up, lock, globe, grid
- Finance: shield, target, diamond, bar-chart, layers
- Crypto: circle-stacked, hexagon, arrow-up, key, database

Each icon wrapped in a styled container (`.icon-geo`): 36px×36px, rounded 10px, accent-tinted bg.

### Rule 2: Add Subtle Texture — Never Flat Backgrounds

❌ **AI vibe:** Setiap section background solid color semua — sterile
✅ **Human vibe:** Subtle dot pattern noise di alternating sections

```css
.dot-noise {
  position: relative;
}
.dot-noise::before {
  content: '';
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  background-image: radial-gradient(circle, var(--dot-color) 1px, transparent 1px);
  background-size: 20px 20px;
  opacity: 0.6;
}
/* Light theme: --dot-color: rgba(0,0,0,0.025); */
/* Dark theme: --dot-color: rgba(255,255,255,0.03); */
```

**Rule:** Terapkan `.dot-noise` pada section dengan background berbeda (alt sections). Jangan semua section — alternating aja.

### Rule 3: Typography — Inter 650, Not Bold 700

❌ **AI vibe:** `font-weight: bold` atau `700` — terlalu tebal, agresif, templat
✅ **Human vibe:** `font-weight: 650` — refined, balanced, editorial

```css
body {
  font-family: Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  font-weight: 400;
  -webkit-font-smoothing: antialiased;
}
h1, h2, h3, h4 {
  font-weight: 650;
  letter-spacing: -0.015em;
  line-height: 1.12;
}
/* Accent words using <em> tag, not <span class="accent"> */
h2 em, h3 em {
  font-style: normal;
  color: var(--accent);
}
```

### Rule 4: Responsive Nav Logo — Must Shrink on Mobile

❌ **AI vibe:** Logo size fixed, kegedean di mobile — "oh ini AI yang bikin"
✅ **Human vibe:** Desktop 28px → Mobile 24px

```css
.nav-logo {
  width: 28px;
  height: 28px;
  border-radius: 7px;
}
@media (max-width: 860px) {
  .nav-logo {
    width: 24px;
    height: 24px;
    border-radius: 6px;
  }
}
```

### Rule 5: Step Markers — Border Circle, Not Emoji Numbers

❌ **AI vibe:** Number di dalam box polos, atau emoji "1️⃣ 2️⃣ 3️⃣ 4️⃣"
✅ **Human vibe:** Circle with border → fills with accent on hover

```css
.step-marker {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  border: 2px solid var(--card-border);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 16px;
  font-weight: 700;
  background: var(--step-bg);
  transition: all 0.4s var(--ease-bounce);
}
.step-item:hover .step-marker {
  border-color: var(--accent);
  background: var(--accent);
  color: #000;
}
```

### Rule 6: Simulation Box — Table Rows, NOT Bullet Lists

❌ **AI vibe:** Statistik ditampilkan sebagai `<ul><li>` — seperti catatan
✅ **Human vibe:** Row-based table dengan subtle divider lines

```html
<div class="sim-panel">
  <div class="sim-label">YOUR MONTHLY REBATE SIMULATION</div>
  <div class="sim-row"><span>Trade 1 lot/day</span><span class="sv">~$30/day</span></div>
  <div class="sim-row"><span>22 trading days</span><span class="sv">~$660/month</span></div>
</div>
```

```css
.sim-panel {
  background: var(--sim-bg);
  border: 1.5px solid var(--sim-border);
  border-radius: 14px;
  padding: 22px;
  max-width: 480px;
}
.sim-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 9px 0;
  border-bottom: 1px solid var(--divider);
}
.sim-row:last-child { border-bottom: none; }
```

### Rule 7: FAQ Toggle — Full-Width ＋/－, Not Just Text

❌ **AI vibe:** Accordion cuma `+/−` inline text, gak ada visual feedback
✅ **Human vibe:** Round button with ＋ → rotate 45° on open → －

```javascript
function tog(btn) {
  var a = btn.nextElementSibling;
  var s = btn.querySelector('.q-mark');
  a.classList.toggle('show');
  s.classList.toggle('open');  // rotate 45°
  s.textContent = a.classList.contains('show') ? '－' : '＋';
}
```

```css
.faq-q .q-mark {
  width: 26px;
  height: 26px;
  border-radius: 50%;
  background: rgba(0,204,102,.07);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 1.3rem;
  color: var(--accent);
  transition: all 0.4s var(--ease-bounce);
  flex-shrink: 0;
}
.faq-q .q-mark.open { transform: rotate(45deg); }
.faq-a {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.5s var(--ease-bounce);
}
.faq-a.show { max-height: 360px; padding-bottom: 22px; }
```

### Rule 8: Card Hover — Lift + background shift, NOT just border change

❌ **AI vibe:** `:hover { border-color: green; }` — cuma ganti border
✅ **Human vibe:** `translateY(-3px)` + accent-tinted background + border color shift

```css
.card {
  transition: all 0.45s var(--ease-bounce);
  background: var(--card-bg);
  border: 1px solid var(--card-border);
}
.card:hover {
  background: var(--card-hover-bg);
  border-color: var(--card-hover-border);
  transform: translateY(-3px);
}
```

### Rule 9: Asymmetry & Visual Breaks

❌ **AI vibe:** Semua card identik, semua grid simetris 3×2, spacing seragam
✅ **Human vibe:** Variasi layout antar section — full-width hero stat, 3-col features, 1×2 about grid, 6-col accounts, 1-col FAQ

Rules untuk visual breaks:
- Hero: asymmetric 2-col grid (text 1.05fr / image 0.95fr)
- Sim panel: set inside a wider stat section, centered with max-width
- About: image + text 50/50 — image with subtle zoom-on-hover
- Accounts: compact tiles with top gradient line decor
- Alternating background sections (solid → alt → solid → alt)

---

## 🎨 Color Palette Selection — Ruxandra Duru Method (Google Design)

Berdasarkan artikel **"Rethinking Color Theory"** oleh Ruxandra Duru (Google Material color designer). Three-step method untuk bikin palette yang intentional & powerful:

### Step 1: Balance — Tentukan Stimulation Target

Setiap palette punya level stimulation: **calm → balanced → energizing**. Hindari ekstrem (apathetic / irritating / overwhelming).

| Target | Cocok Untuk | Warna |
|---|---|---|
| Calm | Portfolio, wellness, SaaS B2B | Low contrast, muted, monochromatic |
| Balanced | Landing page, trading, finance ✅ | Medium contrast, accent pop |
| Energizing | Gaming, promo, launch event | High contrast, vibrant, complementary |

**Rule:** "There is plenty of room to play in the in-between" — stay antara calm dan energizing untuk landing page.

### Step 2: Relate — Ciptakan "Glue" Antar Warna

Warna harus punya kesamaan (shared property) biar palette terasa cohesive. Pilih SATU metode:

- **Relate via Hue:** Ambil dari satu chunk color wheel atau temperature yang sama (e.g. all warm greens + teals). Neutrals juga ikut dihitung!
- **Relate via Intensity:** Semua warna di level chroma/saturation yang mirip
- **Relate via Lightness:** Semua warna di brightness yang seragam

**Default untuk landing page:** Relate via hue (hijau → teal → cyan spectrum) + neutrals.

### Step 3: Complete — Counterbalance dengan Proporsi Dramatis

"When there is a lot of one thing, we yearn for something that counteracts and completes it."

- **Dark ↔ Light:** Background gelap luas → text/CTA terang kecil = satisfying
- **Hue complement:** Warna accent harus berlawanan di color wheel (green accent ↔ subtle warm/rose undertones)
- **Proporsi:** 80% dominant, 15% secondary, 5% accent — proporsi dramatis = lebih satisfying

### 🫀 Prinsip Tambahan: Follow Your Feeling

Sebelum finalisasi palette, tanya: "Apa gut feeling yang muncul?" Target emotion untuk landing page:
- ✅ Joy, warmth, calm, trust — bagus
- ⚠️ Nostalgia, bittersweetness — bisa powerful tapi hati-hati
- ❌ Irritation, indifference, dislike — adjust ulang

---

## 🧠 M3 Expressive Design Principles (Google Design)

Berdasarkan research **"Better, Easier, Emotional UX"** — 46 studi, 18,000+ partisipan. Expressive design = make users **feel something**.

### Five Expressive Pillars

| Pilar | Manifestasi di Landing Page |
|---|---|
| **Color** | Accent bold, background atmospheric, contrast intentional |
| **Shape** | Rounded cards (12-16px), organic blobs for hero bg, asymmetrical sections |
| **Size** | CTA 1.5-2x lebih besar dari teks body, hero headline 3-4x body |
| **Motion** | Spring physics, staggered card reveal, hover lift |
| **Containment** | ⚡ **KEY PRINCIPLE** — CTA dalam explicit container, bukan cuma whitespace |

### ⚡ Containment Principle (CRITICAL)

Research Google: **users spot key UI elements 4x faster** dengan proper containment.

**❌ Flat Design (avoid):**
```css
/* CTA cuma dikelilingi whitespace — lambat ditemukan */
.cta { margin-top: 40px; }
```

**✅ Expressive Containment (use):**
```css
/* CTA dalam container eksplisit — high contrast, large, separated */
.cta-container {
  background: light-dark(rgba(0,180,80,0.08), rgba(0,204,102,0.12));
  border: 2px solid light-dark(rgba(0,180,80,0.2), rgba(0,204,102,0.2));
  border-radius: 20px;
  padding: 32px;
}
.cta-btn {
  font-size: 1.25rem;
  padding: 16px 48px;
  /* 2x lebih besar dari button biasa */
}
```

**Rules:**
1. Primary CTA selalu dalam container dengan border/background eksplisit
2. CTA button minimal 1.5x ukuran button sekunder
3. Color contrast CTA vs background ≥ 5:1
4. Jangan pernah isolate CTA cuma dengan whitespace

---

## 🎬 Motion Design — Spring Physics Tokens

Material Expressive 2026: motion adalah first-class design token, bukan afterthought.

### Spring Easing (linear() function)
```css
:root {
  /* Responsive spring — snappy, no overshoot (default untuk UI) */
  --spring-responsive: linear(0, 0.009, 0.035 2.1%, 0.141 4.4%, 0.723 12.9%, 0.938 16.7%, 1.017 19.1%, 1.067, 1.099 24%, 1.114 25.7%, 1.115 27.5%, 1.097 30.2%, 1.033 38.3%, 1.011 43.1%, 0.998 53.5%, 1 63.8%, 1.002);

  /* Expressive spring — bouncy, slight overshoot (untuk CTA, accent elements) */
  --spring-expressive: linear(0, 0.006, 0.025 2.8%, 0.101 6%, 0.413 14%, 0.64 18.8%, 0.955 28.2%, 1.05 33.2%, 1.088 36%, 1.103 38.7%, 1.102 41.6%, 1.084 45.3%, 1.015 56.8%, 0.997 63.5%, 0.994 72%, 1.001 85.5%, 1);
}
```

### Motion Patterns
```css
/* Card hover — lift + scale via expressive spring */
.card {
  transition: transform 0.4s, box-shadow 0.4s;
  transition-timing-function: var(--spring-expressive);
}
.card:hover {
  transform: translateY(-4px) scale(1.02);
  box-shadow: 0 12px 32px var(--card-shadow);
}

/* Staggered entrance — cards appear one by one */
.card:nth-child(1) { animation-delay: 0ms; }
.card:nth-child(2) { animation-delay: 80ms; }
.card:nth-child(3) { animation-delay: 160ms; }
.card:nth-child(4) { animation-delay: 240ms; }

@keyframes cardIn {
  from { opacity: 0; transform: translateY(24px); }
  to { opacity: 1; transform: translateY(0); }
}
.card {
  animation: cardIn 0.6s var(--spring-expressive) both;
}

/* Float CTA button — subtle pulse */
.float-cta {
  animation: floatPulse 2s var(--spring-expressive) infinite;
}
@keyframes floatPulse {
  0%, 100% { box-shadow: 0 4px 16px var(--accent-glow); }
  50% { box-shadow: 0 8px 28px var(--accent-glow); }
}
```

**Motion rules:**
- Gunakan `--spring-responsive` untuk UI transitions (nav, toggle, form)
- Gunakan `--spring-expressive` untuk CTA, cards, accent elements
- Durasi: 200-400ms untuk micro-interactions, 400-600ms untuk entrance
- Stagger cards: delay 60-100ms per card untuk cascade effect

---

## Design System — Modern CSS 2026

### CSS Variables (Design Tokens)
```css
/* Base tokens */
:root {
  --accent: #00cc66;
  --accent-glow: rgba(0,204,102,0.35);
  --radius: 12px;
  --radius-sm: 8px;
  --font: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  accent-color: var(--accent);
  
  /* Spring motion tokens */
  --spring-responsive: linear(0, 0.009, 0.035 2.1%, 0.141 4.4%, 0.723 12.9%, 0.938 16.7%, 1.017 19.1%, 1.067, 1.099 24%, 1.114 25.7%, 1.115 27.5%, 1.097 30.2%, 1.033 38.3%, 1.011 43.1%, 0.998 53.5%, 1 63.8%, 1.002);
  --spring-expressive: linear(0, 0.006, 0.025 2.8%, 0.101 6%, 0.413 14%, 0.64 18.8%, 0.955 28.2%, 1.05 33.2%, 1.088 36%, 1.103 38.7%, 1.102 41.6%, 1.084 45.3%, 1.015 56.8%, 0.997 63.5%, 0.994 72%, 1.001 85.5%, 1);
}
```

### Design Tokens — Full Variable Set
```css
/* Dark Theme */
[data-theme="dark"] {
  --bg: #0a0a0f;
  --bg2: #111118;
  --text: #e0e0e0;
  --text2: #fff;
  --card-bg: rgba(255,255,255,0.02);
  --card-border: rgba(255,255,255,0.06);
  --card-hover: rgba(0,204,102,0.05);
  --card-hover-border: rgba(0,204,102,0.22);
  --card-shadow: rgba(0,0,0,0.3);
  --nav-bg: rgba(10,10,15,0.94);
  --hero-glow: rgba(0,204,102,0.06);
  --container-accent-bg: rgba(0,204,102,0.12);
  --container-accent-border: rgba(0,204,102,0.2);
}

/* Light Theme */
[data-theme="light"] {
  --bg: #f5f6f8;
  --bg2: #ffffff;
  --text: #333;
  --text2: #111;
  --card-bg: #fff;
  --card-border: #e4e6ea;
  --card-hover: rgba(0,180,80,0.03);
  --card-hover-border: rgba(0,180,80,0.28);
  --card-shadow: rgba(0,0,0,0.08);
  --nav-bg: rgba(255,255,255,0.95);
  --hero-glow: rgba(0,180,80,0.03);
  --container-accent-bg: rgba(0,180,80,0.08);
  --container-accent-border: rgba(0,180,80,0.2);
}
```

---

## 🔴 Anti-Patterns

**Jangan:**
- Hotlink gambar dari sumber eksternal (Valetax, broker, dll) — selalu self-host
- Pakai CSS attribute selectors `[lang]` untuk bilingual — pakai separate div blocks
- Campur EN dan ID di satu section yang sama
- Bikin judul section terlalu teknis — fokus ke benefit user
- Gunakan framework JS berat — single HTML/CSS file aja
- Pakai JS animation library — View Transitions API udah native
- Definisikan warna manual per-element — pakai CSS variables + `light-dark()`
- **Isolate CTA cuma dengan whitespace** — selalu kasih container eksplisit (border/background)
- Gunakan cubic-bezier easing — spring physics `linear()` lebih expressive
- Pilih warna tanpa method — ikuti Ruxandra Duru 3-step (balance→relate→complete)
- **Pakai emoji sebagai section icons** — selalu SVG inline geometric shapes
- **Biarin background solid semua** — alternating dot-noise texture
- **Font-weight 700/bold** — pakai 650 untuk refined look
- **Nav logo ukuran fixed** — responsive shrink di mobile
- **Step marker polos atau emoji** — border circle + fill accent on hover
- **Simulasi/stat box pakai bullet list** — gunakan table rows dengan divider
- **FAQ accordion cuma text +/−** — pakai button bulat dengan rotate animation

**Gunakan Python untuk complex multi-line edits** — tool `edit` kadang struggle dengan exact whitespace matching di blok besar.

---

## SEO Pack Checklist

- [ ] `<meta name="color-scheme">` — dark light (tells Google + Apple bots about theme support)
- [ ] `<meta name="view-transition" content="same-origin">` — enables VT for crawlers
- [ ] `<title>` dengan pipe separator + keyword
- [ ] `<meta name="description">` — keyword-rich, 150-160 char
- [ ] `<meta name="keywords">` — 8-12 targeted keywords
- [ ] `<meta name="robots">` — `index, follow`
- [ ] `<link rel="canonical">`
- [ ] `<link rel="alternate" hreflang="x-default">`
- [ ] `<link rel="alternate" hreflang="en">`
- [ ] `<link rel="alternate" hreflang="id">`
- [ ] OG: title, description, image, url, locale, locale:alternate
- [ ] Twitter Card: summary_large_image
- [ ] JSON-LD: FAQPage (synced with visible FAQ)
- [ ] JSON-LD: Organization
- [ ] JSON-LD: BreadcrumbList
- [ ] Optional: JSON-LD HowTo (if step-by-step guide)

---

## Browser Support Strategy

| Feature | Support | Fallback |
|---|---|---|
| `light-dark()` | Chrome 123+, FF 120+, Safari 17.5+ | `[data-theme]` CSS variables |
| View Transitions | Chrome 125+, Edge 125+ | Instant toggle (no animation) |
| Container Queries | Chrome 105+, FF 110+, Safari 16+ | `@media` queries |
| `color-scheme` | All modern browsers | No-op on old browsers |
| `accent-color` | Chrome 93+, FF 92+, Safari 15.4+ | Default browser accent |
| `linear()` easing | Chrome 113+, FF 112+, Safari 17.2+ | `cubic-bezier` fallback |

**Rule:** Always include `[data-theme]` variable fallback. Use `@supports` to deliver `light-dark()` as progressive enhancement. View Transitions wrapped in `if (document.startViewTransition)` check. Spring `linear()` backed by `cubic-bezier(0.2, 0, 0, 1)`.

---

## Quality Gate
Sebelum selesai, pastikan:
1. `curl` HTTP 200
2. Toggle EN/ID berfungsi — ID block tidak blank
3. Toggle dark/light berfungsi — tidak ada elemen yang hilang di light mode
4. View Transitions smooth (Chrome/Edge) atau instant fallback (FF/Safari)
5. `color-scheme` meta + CSS property terpasang
6. Semua gambar self-hosted (relative path `img/...`)
7. Favicon set
8. FAQ answers match antara visible HTML dan JSON-LD
9. Mobile responsive (Container Queries + @media fallback)
10. `light-dark()` with `@supports` guard — no broken colors on old browsers
11. CTA dalam explicit container (bukan cuma whitespace) — M3 containment principle
12. Spring motion tokens terpasang dengan cubic-bezier fallback
13. Cards ada staggered entrance animation
14. Hover effects pakai spring-expressive easing
15. **ZERO emoji sebagai section icons** — semua SVG inline geometric
16. **Dot-noise texture** di alternating section backgrounds (tidak semua)
17. **Font-weight 650** untuk headings, bukan 700/bold
18. **Nav logo responsive** — lebih kecil di mobile
19. **Step markers** berupa border circle → fill on hover
20. **Sim/stat panels** table rows dengan divider, bukan ul/li bullets
21. **FAQ toggle** full-width ＋/－ dengan tombol bulat animasi rotate
