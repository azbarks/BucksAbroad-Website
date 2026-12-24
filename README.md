# Bucks Abroad Website

Marketing landing page for [Bucks Abroad](https://github.com/azbarks/ConvertIt) — the iOS travel companion app for currency, bill/tip, and unit conversion.

Static site, no build step or dependencies. To be published as GitHub repo **BucksAbroad-Website**
with GitHub Pages → https://azbarks.github.io/BucksAbroad-Website — `../../../app_web/index.html` links to
`help.html`, so keep that repo name and filename.

## Structure

- `index.html` — landing page
- `help.html` — how to use the app (Currency / Units / Bill / Admin tabs, tip, card-or-cash,
  quoted rate); keep in sync with the app's behavior
- `privacy.html` — App Store privacy-policy URL. Must match the app: the only network call is the
  daily exchange-rate fetch from open.er-api.com; settings are on-device only (UserDefaults); no permissions
- `support.html` — App Store support URL (email azbarks@gmail.com)
- `styles.css` — shared styling (header with Help / Privacy / Support links, footer)
- `pages.css` — extra styling for the help, privacy and support pages
- `assets/` — app icon and App Store screenshots (pulled from the Bucks Abroad Xcode project)

## Local preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploying

This is plain static HTML/CSS, so it can be hosted anywhere — GitHub Pages, Netlify, Vercel, or any static host. For GitHub Pages: push to this repo, then enable Pages in the repo settings pointing at the `main` branch root.

## To do

- [ ] Swap the two "Coming soon to the App Store" labels in `index.html` for a button linking to the live App Store listing once approved
- [ ] Replace with the official Apple "Download on the App Store" badge artwork once the app is live (currently a plain "Coming soon" label since the app isn't published yet)
