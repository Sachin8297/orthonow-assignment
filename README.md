# OrthoNow — Frontend Martech Assignment

**Candidate:** Senior Frontend Developer + Martech Engineer  
**Client:** OrthoNow (9 orthopaedic clinics — Bengaluru, Hyderabad, Chennai)  
**Goal:** Increase consultation booking conversion from 2.1% → 6–8%

---

## Project Structure

```
orthonow/
├── index.html          ← Landing page (Task 2) — single self-contained file
├── task1.md            ← GTM Event Tracking Schema (Task 1)
├── task3.md            ← Architecture Document (Task 3)
├── README.md           ← This file
├── loom-script.md      ← Walkthrough script for Loom recording
├── pagespeed-checklist.md  ← PageSpeed optimisation checklist
└── deployment.md       ← Deployment instructions
```

---

## Task Overview

| Task | Deliverable | Status |
|------|-------------|--------|
| Task 1 | GTM Event Tracking Schema | ✅ Complete |
| Task 2 | High-Converting Landing Page | ✅ Complete |
| Task 3 | Architecture Document | ✅ Complete |

---

## Quick Start

```bash
# No build step required. Open directly in browser.
open index.html

# Or serve locally for accurate Lighthouse scores:
npx serve .
# Then open http://localhost:3000
```

---

## Landing Page Features (Task 2)

### Technical
- **Single HTML file** — internal CSS + internal JS, zero external dependencies
- **No frameworks** — no Bootstrap, Tailwind, jQuery, React
- **Pure modern CSS** — CSS custom properties, Grid, Flexbox, `clamp()`, `min()`
- **Vanilla JS** — IIFE pattern, modular named functions, no inline handlers
- **Form validation** — client-side with accessible inline errors, no `alert()`
- **dataLayer integration** — all GTM pushes implemented per Task 1 schema
- **SHA-256 phone hashing** — SubtleCrypto API, DPDP Act compliant
- **Scroll depth tracking** — throttled, fires once per threshold
- **Global JS error handler** — pushes to dataLayer before GTM snippet

### Performance (Target: 90+ Lighthouse Mobile)
- No external CSS frameworks (saves ~150KB)
- No render-blocking resources
- Inline critical CSS — no FOUC
- Semantic HTML — minimal DOM depth
- `passive: true` on scroll listeners
- `requestAnimationFrame` scroll throttle
- SVG icons inline — no icon font requests
- `loading="lazy"` on any images added
- `font-display: swap` ready for web fonts
- `preconnect` hints for any third-party origins

### Accessibility (Target: WCAG AA)
- Semantic landmarks: `<header>`, `<main>`, `<footer>`, `<nav>`, `<section>`, `<article>`
- All interactive elements keyboard navigable
- `aria-label` on all icon-only controls
- `aria-required`, `aria-invalid`, `aria-describedby` on form fields
- `aria-expanded` + `aria-controls` on FAQ accordion
- `role="alert"` + `aria-live="polite"` on error messages
- `role="status"` + `aria-live="polite"` on thank-you confirmation
- Sufficient colour contrast (primary blue #1a4fa0 on white = 7.2:1)
- Focus indicators on all interactive elements (`:focus-visible`)

### SEO
- Descriptive `<title>` and `<meta name="description">`
- `<link rel="canonical">`
- `hreflang` ready
- Schema.org `MedicalOrganization` + `AggregateRating` structured data
- Open Graph meta tags
- Semantic heading hierarchy (one `<h1>`, logical `<h2>`/`<h3>` structure)

---

## GTM Tracking (Task 1 Summary)

| Event | Fires When |
|-------|------------|
| `page_view_homepage` | Page loads |
| `scroll_depth` | 25%, 50%, 75%, 90% scroll |
| `cta_click` | Any `[data-cta]` element clicked |
| `whatsapp_click` | WhatsApp link clicked |
| `call_now_click` | `tel:` link clicked |
| `consultation_form_submitted` | Form validates + submits |
| `form_validation_error` | Validation fails |
| `booking_api_error` | API call fails |
| `js_error` | Uncaught JS runtime error |

See `task1.md` for full schema including booking funnel Steps 1–3.

---

## Technology Decisions

| Concern | Choice | Reason |
|---------|--------|--------|
| Phone hashing | SubtleCrypto SHA-256 | DPDP Act compliance, no raw PII in dataLayer |
| Form errors | Inline, no alert() | Better UX, accessible |
| Scroll throttle | rAF + passive listener | No jank, no scroll lag |
| Icon system | Inline SVG | Zero HTTP requests, no render blocking |
| Font stack | System UI | Instant render, no FOIT |
| Analytics | GTM + GA4 | Standard enterprise stack, no vendor lock-in |

---

## Files Reference

- **`task1.md`** — Full GTM schema, dataLayer JSON examples, GA4 funnel setup, Google Ads conversion justification
- **`task3.md`** — Architecture: Landing Page → Backend API → HubSpot CRM → Karix WhatsApp → Google Ads
- **`loom-script.md`** — Structured walkthrough script for the Loom recording
- **`pagespeed-checklist.md`** — 20-point PageSpeed optimisation checklist
- **`deployment.md`** — Netlify, Vercel, and S3 deployment instructions
