---
name: "landing-page-builder"
description: "Google Design + kill AI vibe: SVG icons, noise texture, Inter 650, asymmetric cards, responsive nav, hand-crafted feel"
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
  <float tg button>
  <script>setLang + toggleTheme + FAQ toggle</script>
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
- **Float Telegram button:** bottom-right, green, bounce animation
- **Glass-morphism cards:** transparent bg with subtle border, hover highlight
- **Responsive:** works on mobile/tablet/desktop

**Modern CSS 2026:**
- **`color-scheme`:** `<meta name="color-scheme" content="dark light">` + CSS property — tells browser native UI (scrollbars, form controls) to match current theme
- **`light-dark()`:** Native CSS function to define both colors in ONE declaration: `color: light-dark(#333, #fff)` — no more verbose `:root`/`[data-theme]` variable blocks (with fallback)
- **View Transitions API:** `document.startViewTransition()` for smooth crossfade when toggling dark/light or switching language blocks — zero library, native browser API
- **Container Queries:** `@container` for component-level responsive behavior instead of viewport-only `@media` — cards adapt to their parent width regardless of screen size
- **`accent-color`:** Set form element accent to brand green: `accent-color: var(--accent)`

### 4. Image Handling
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
