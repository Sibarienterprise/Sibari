# Sibari Foundation website

Static website for Sibari Foundation (Noord, Aruba), exported from the Claude Design file "Sibari Foundation v4". Available in Papiamento, English and Spanish.

## Structure

- `index.html` — the site (design v4)
- `SibariLogo.dc.html` — logo component used by the header and footer
- `support.js`, `image-slot.js` — design runtime (generated; do not edit)
- `vendor/` — React 18.3.1, served locally instead of from a CDN
- `assets/` — photos and flyers

## Run locally

No build step. Serve the folder with any static server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly from disk will not work, because the page loads its logo component over HTTP.

## Deploy

Works on any static host (GitHub Pages, Netlify, Vercel) with the repository root as the publish directory. `.nojekyll` is included so GitHub Pages serves the dotfile `.image-slots.state.json`.

## Not yet wired up

The forms (student sign-up, meeting-room booking, sponsor, volunteer, contact) currently only show a "sent" confirmation in the browser; they do not send data anywhere yet. Connect them to a form service or email before launch.
