# Versalo landing page

One-page landing page for **Versalo**, a fictional app that translates Shopify stores into 30 languages.

- Static: a single `index.html` with CSS and JS inline. No framework, no web fonts, no third-party scripts, so it loads fast on mobile.
- `og-image.png`: 1200×630 Open Graph image.
- Signup form: client-side validation (empty name, invalid email) with an error next to each field. A valid submit shows a success message without reloading and runs
  `window.dataLayer.push({event: "generate_lead", plan: "starter"})`.
  It is a demo: the form sends no data anywhere.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.
If the repo name or host changes, update the canonical, `og:url` and `og:image` URLs in `index.html`.
