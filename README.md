# PesoPal Website

Marketing landing page for [PesoPal](https://github.com/azbarks/ConvertIt) — the iOS travel companion app for currency, bill/tip, and unit conversion.

Static site: `index.html` + `styles.css`, no build step or dependencies.

## Structure

- `index.html` — page content
- `styles.css` — all styling
- `assets/` — app icon and App Store screenshots (pulled from the PesoPal Xcode project)

## Local preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploying

This is plain static HTML/CSS, so it can be hosted anywhere — GitHub Pages, Netlify, Vercel, or any static host. For GitHub Pages: push to this repo, then enable Pages in the repo settings pointing at the `main` branch root.

## To do

- [ ] Swap the "Download on the App Store" button link to the live App Store listing once approved
- [ ] Replace with the official Apple "Download on the App Store" badge artwork once the app is live (currently a plain styled button since the app isn't published yet)
