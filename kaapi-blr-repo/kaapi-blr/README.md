# ☕ KAAPI.BLR

A Gen Z–coded coffee ordering app for Bengaluru, built as a single static HTML file.

## Features
- Real-time 3D glass cup (Three.js r128): drag to spin, swap drinks, live brewing animation with latte art
- Mood filters, search, favourites, caffeine meter (400 mg daily limit)
- Café vibe check: wifi, plugs, noise, live seats, laptop-friendly filter
- Customisation, pickup slots, tip, split bill, promo code (`KAAPI10`)
- Beans subscription (10% off drinks), rewards tiers and streak
- Dark/light theme

All products and café data are sample data. Progress is saved in `localStorage`.

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server` and visit http://localhost:8000.

## Deploy
Push to `main`. The included GitHub Actions workflow publishes the site with GitHub Pages
(Settings → Pages → Source: **GitHub Actions**).
