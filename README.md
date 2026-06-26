# RePeat Soil Solutions — Concept Website

A single-page concept website (Home, Products, Shop, Trade, Contact) with a
working basket, filters, form validation and scroll/entrance animations.

## Deploy to GitHub Pages

1. Create a new GitHub repository and push the **contents of this `deploy/`
   folder** to the repo root (so `index.html` sits at the top level):

   ```bash
   git init
   git add .
   git commit -m "RePeat concept site"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```

2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source = Deploy from a branch**,
   **Branch = main**, **Folder = / (root)**, and Save.
4. Your site goes live at `https://<you>.github.io/<repo>/` within a minute or two.

## Notes

- Must be served over HTTP(S) — GitHub Pages does this automatically. Opening
  `index.html` directly from disk (`file://`) will not load the page components,
  because the browser blocks local file fetches.
- Fonts (STIX Two Text, League Spartan) load from Google Fonts, so the live site
  needs internet access.
- This is a concept build: the basket and forms are simulated (no real checkout,
  payment, or email is sent). Prices, phone, email and address are placeholders.

## Files

- `index.html` — the site
- `support.js` — runtime
- `Logo.dc.html`, `Medallion.dc.html` — embedded components
- `assets/` — photography, packaging renders, logo, hero video
