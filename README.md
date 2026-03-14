# OffsetSolid — Music Creator Portfolio

A cinematic, typography-driven portfolio site for **Aidan Siliceo-Roman** (OffsetSolid), rebuilt from a Wix site using the Field Day Sound design language.

## Stack

- **Pure HTML/CSS/JS** — no build step, no framework
- **Hosted on Cloudflare Pages** — static deployment
- **Fonts**: Bebas Neue (display) + DM Sans (body) via Google Fonts

## Features

- Horizontal drag carousel for featured work
- Custom cursor with trailing ring
- Scroll-reveal animations
- 5 client-side routed pages (Home, About, Projects, Gallery, Contact)
- Fully responsive (mobile hamburger nav, stacked grids)
- Grayscale-to-color image hover transitions

## Local Development

Just open `index.html` in a browser. No build tools required.

## Deploy to Cloudflare Pages

1. Push this repo to GitHub
2. Go to [Cloudflare Dashboard → Pages](https://dash.cloudflare.com/?to=/:account/pages)
3. Click **Create a project** → **Connect to Git**
4. Select this repo
5. Build settings:
   - **Build command**: _(leave empty)_
   - **Build output directory**: `/`
6. Deploy