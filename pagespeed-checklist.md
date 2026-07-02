# PageSpeed Optimisation Checklist — OrthoNow Landing Page

Target: **90+ Lighthouse Mobile Performance Score**

---

## ✅ Already Implemented

| # | Optimisation | Status | Impact |
|---|-------------|--------|--------|
| 1 | **No external CSS frameworks** (no Bootstrap, Tailwind) | ✅ Done | Saves ~150KB, eliminates render-blocking stylesheet |
| 2 | **No external JavaScript libraries** (no jQuery, no React) | ✅ Done | Saves ~90KB, reduces JS parse time |
| 3 | **Inline CSS** — no separate stylesheet HTTP request | ✅ Done | Eliminates render-blocking resource |
| 4 | **Inline JS** — no separate script file HTTP request | ✅ Done | Reduces round-trips |
| 5 | **System UI font stack** — `'Segoe UI', system-ui, -apple-system` | ✅ Done | Zero FOIT, instant text render |
| 6 | **Inline SVG icons** — no icon font (Font Awesome etc.) | ✅ Done | No extra HTTP request, no FOIT |
| 7 | **`passive: true` on scroll listener** | ✅ Done | Eliminates scroll blocking |
| 8 | **`requestAnimationFrame` scroll throttle** | ✅ Done | Prevents layout thrashing |
| 9 | **Semantic HTML** — minimal DOM depth | ✅ Done | Faster layout calculation |
| 10 | **CSS custom properties** — no CSS-in-JS runtime | ✅ Done | Zero JS overhead for styling |
| 11 | **`clamp()` for responsive type** — no media query per font | ✅ Done | Simpler render tree |
| 12 | **`content-visibility: auto`** can be added to below-fold sections | ⬜ Recommended | Reduces initial render time ~30% |

---

## ⬜ Recommended Before Production

| # | Optimisation | Priority | Instructions |
|---|-------------|----------|-------------|
| 13 | **Add `<link rel="preconnect" href="https://www.googletagmanager.com">`** | High | Add in `<head>` before GTM snippet. Reduces GTM DNS lookup time. |
| 14 | **Defer GTM** — move GTM snippet to end of `<body>` or add `defer` | High | GTM is already commented out; when enabled, ensure it loads after LCP |
| 15 | **Compress HTML** — minify before deployment | High | Use `html-minifier-terser` CLI or enable Netlify asset optimisation. Saves ~20–40% of file size. |
| 16 | **Add `loading="lazy"` to any below-fold images** | High | If real doctor photos are added, always add `loading="lazy" decoding="async"` |
| 17 | **Add explicit `width` and `height` attributes to `<img>` elements** | High | Prevents Cumulative Layout Shift (CLS). Reserve space before image loads. |
| 18 | **Serve fonts from local system or use `font-display: swap`** | Medium | If Google Fonts are added later: `?display=swap` parameter and `<link rel="preload">` |
| 19 | **Enable Brotli compression on server** | High | Reduces transferred HTML by ~70% vs gzip. Enabled by default on Netlify/Vercel. |
| 20 | **Set `Cache-Control: max-age=31536000, immutable`** for assets | Medium | For any hashed static assets. Landing page HTML: `Cache-Control: no-cache` (always fresh). |
| 21 | **Add `<meta name="theme-color" content="#1a4fa0">`** | Low | Improves PWA score and branded browser chrome on mobile |
| 22 | **Add `apple-touch-icon` and `favicon.ico`** | Low | Prevents 404 requests from browser |
| 23 | **Add `content-visibility: auto` to below-fold sections** | Medium | Reduces initial paint work. Add to `.section` classes below the hero. |
| 24 | **Subresource Integrity (SRI) for any CDN scripts** | Medium | If any third-party scripts are added, add `integrity` + `crossorigin` attributes |

---

## Core Web Vitals Targets

| Metric | Target | Strategy |
|--------|--------|----------|
| **LCP** (Largest Contentful Paint) | < 2.5s | Hero section is pure CSS + text — no image to load. LCP element is likely the `<h1>`. |
| **FID / INP** (Interaction to Next Paint) | < 200ms | Minimal JS. No heavy libraries. Event listeners are lightweight. |
| **CLS** (Cumulative Layout Shift) | < 0.1 | No dynamically injected content above fold. Form card has fixed height. |
| **TTFB** (Time to First Byte) | < 800ms | Static file on CDN (Netlify/Vercel) — typically < 50ms. |
| **FCP** (First Contentful Paint) | < 1.8s | Inline CSS, system fonts, no blocking resources. |

---

## Lighthouse Audit Commands

```bash
# Serve locally first
npx serve . -p 3000

# Run Lighthouse CLI (install once: npm i -g lighthouse)
lighthouse http://localhost:3000 \
  --preset=perf \
  --emulated-form-factor=mobile \
  --output=html \
  --output-path=./lighthouse-report.html

# Open report
open lighthouse-report.html
```

---

## GTM Performance Note

Google Tag Manager adds ~100–200ms to page load on mobile. To minimise impact:

1. Load GTM with `async` attribute (default in GTM snippet)
2. Use GTM's "Server-side GTM" for production to move tracking off the browser
3. Avoid adding synchronous tags in GTM — always mark third-party tags as "Non-blocking"
4. Use GTM's Tag Sequencing to load analytics tags after the LCP event fires
