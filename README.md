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

## Forms

All forms (project sign-up, meeting room, sponsor, volunteer, internship, contact) are emailed through [FormSubmit](https://formsubmit.co) to the address in `SIBARI_FORMS` near the bottom of `index.html`.

- **Activate once:** the first time a form is sent from the live site, FormSubmit emails an activation link to that address. Click it; until then nothing is delivered.
- **Hide the address (optional):** after activation FormSubmit gives a random alias. Put it in `formsubmitId` in place of the email address.
- **WhatsApp alert:** after each email, a WhatsApp message is sent through [CallMeBot](https://www.callmebot.com) to `whatsappPhone`. Get a free API key from CallMeBot for that number and put it in `callmebotApiKey`. While the key is empty, no WhatsApp alerts are sent.
- A hidden `_honey` field filters simple spam bots.
