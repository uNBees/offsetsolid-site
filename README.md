# OffsetSolid — Portfolio Site

A cinematic, typography-driven portfolio website for Aidan Siliceo-Roman (OffsetSolid) — multi-instrumentalist, vocalist, producer, and composer.

🌐 **Live Site**: https://offsetsolid-site.unbeesc9m3-cloudflare-5b4.workers.dev/

---

## About

This site was rebuilt from scratch as a custom-coded replacement for an existing Wix site. The design is bold oversized typography, ultra-dark cinematic aesthetic, and a horizontal drag carousel for featured work.

---

## Pages

| Page | Description |
|---|---|
| **Home** | Full-screen hero, horizontal drag carousel, about strip, services block |
| **About** | Biography, experience timeline |
| **Projects** | Featured work including YouTube, Silverfish, Jupiter/Katabasis, Chance Of Rain, Les Échecs, Plants With Teeth |
| **Gallery** | Performance photos, gear photos, gear list |
| **Contact** | Contact info and form |

---

## Tech Stack

- **Pure HTML / CSS / JS** — single `index.html` file, no framework, no build tools
- **Fonts**: Bebas Neue (display) + DM Sans (body) via Google Fonts
- **Hosting**: Cloudflare Pages (static deployment, no build step)
- **Routing**: Client-side hash routing (`#home`, `#about`, `#projects`, `#gallery`, `#contact`)

---

## Design System

| Property | Value |
|---|---|
| Background | `#0a0a0a` (near-black) |
| Accent | `#d4ff00` (electric green) |
| Text | `#e8e8e8` (off-white) |
| Display Font | Bebas Neue (up to 16rem) |
| Body Font | DM Sans (300/400) |

**Key effects:** Custom cursor, scroll-reveal animations, grayscale-to-color image hovers, horizontal drag carousel

---

## Project Structure

```
offsetsolid-site/
├── index.html        ← The entire site (all 5 pages in one file)
├── README.md         ← This file
└── .gitignore
```

---

## Deployment

Hosted on **Cloudflare Pages** with automatic deployment on every push to `main`.

- Build command: *(none — static site)*
- Build output directory: `/`
- Branch: `main`

---

## Roadmap

- [ ] Fix smooth ticker scrolling
- [ ] Host images locally (currently loading from Wix CDN)
- [ ] Replace placeholder backgrounds with looping videos
- [ ] Wire up contact form
- [ ] Add Open Graph meta tags for social sharing
- [ ] Add custom domain