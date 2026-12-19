# Safa Pars — Iranian Stone & Custom Columns

Bilingual (English / فارسی) catalogue website for **Safa Pars**, a supplier of Iranian natural stone:
travertine, marmarite (marble) and crystalline marble, plus custom stone columns.

**Live site:** [safapars.ir](https://safapars.ir)

## What is in this repo

- `index.html` — English home page
- `fa.html` — Persian home page (RTL)
- `iranian-travertine/`, `marmarite/`, `crystalline-marble/` — stone type pages
- `stone-types/`, `custom-stone-columns/`, `custom-stone-columns-guide/`, `stone-columns-custom-selection/` — guide and column pages
- `photos/` — stone photos used on the pages
- `sitemap.xml`, `robots.txt`, `404.html`, `favicon.png`, `og-image.jpg`, `apple-touch-icon.png`
- `_headers`, `_redirects` — Netlify rules for caching and redirects (Persian home is served at the root)

## Tech

Plain static HTML, CSS and JavaScript. No build step, no dependencies.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy

Upload the folder to any static host (Netlify settings are already in `_headers` and `_redirects`).

---

© Safa Pars. All rights reserved.
