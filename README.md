# Singapore SME Web Performance Checklist

A practical, no-nonsense checklist for getting a small-business website to pass **Core Web Vitals** — written from real audits of production sites serving the Singapore market (clinics, retailers, F&B, B2B services).

Maintained by the team at **[SGBP — Singapore Build Partners](https://sgbp.tech)**, a Singapore-focused web design, web development and AI-integration studio.

---

## Why this exists

Most SME sites in Singapore fail Core Web Vitals not because of exotic problems, but because of the same 8–10 fixable issues repeated across every build. This is the checklist we run before any site ships.

## 1. Largest Contentful Paint (LCP) — target < 2.5s

- [ ] Hero image served as WebP/AVIF, correctly sized for the breakpoint
- [ ] `fetchpriority="high"` on the LCP image
- [ ] No render-blocking fonts — `font-display: swap` + preload the primary font
- [ ] Above-the-fold CSS inlined; defer the rest
- [ ] CDN in front of static assets (Cloudflare / Vercel edge)

## 2. Interaction to Next Paint (INP) — target < 200ms

- [ ] Break up long tasks; avoid >50ms main-thread blocks
- [ ] Lazy-load third-party scripts (chat widgets, analytics, pixels)
- [ ] Debounce expensive input handlers
- [ ] Avoid layout thrashing in scroll/resize listeners

## 3. Cumulative Layout Shift (CLS) — target < 0.1

- [ ] Explicit `width`/`height` (or aspect-ratio) on every image and embed
- [ ] Reserve space for ads, banners, and cookie notices
- [ ] Preload web fonts to avoid FOIT/FOUT shifts

## 4. Singapore-specific notes

- [ ] Test on real 4G, not just desktop — most SG SME traffic is mobile
- [ ] Check load from both SG and overseas (diaspora / regional buyers)
- [ ] PDPA-compliant cookie banner that does **not** tank CLS

---

## Tools we actually use

- Lighthouse CI in the build pipeline
- WebPageTest (Singapore test node)
- Chrome DevTools Performance panel for INP traces

---

## About SGBP

We build and maintain fast, accessible websites for Singapore SMEs — web design, web development, e-commerce and AI integrations. If you want this checklist run against your live site, get in touch at **[sgbp.tech/contact](https://sgbp.tech/contact)**.

> Found something missing? Open an issue or PR — contributions welcome.

— [SGBP — Singapore Build Partners](https://sgbp.tech)
