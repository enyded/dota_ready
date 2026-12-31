# ReAccept — landing page

Static site for the ReAccept landing page. Plain HTML/CSS, no build step, no JS framework.
Keep `/#referrals` stable for the Windows invite dialog. `/#rewarded` explains Android
ad rewards and compares free, invite and paid access.

This directory is its own git repository (remote: `https://github.com/enyded/dota_ready.git`),
separate from the main monorepo — it's excluded from the monorepo's history via `.gitignore`
(`/landing/`).

## Preview locally

```powershell
cd landing
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Screenshots and localization

Screenshots live per-locale under `assets/screenshots/<locale>/`, e.g. `assets/screenshots/en/`,
`assets/screenshots/ru/`. `en/` is the **default/fallback set** — every screenshot must exist
there. The site serves ten languages with a language switcher. The localized pages currently
reuse English screenshots. When adding translated captures, check the generated image paths
and keep English assets available for every missing translation.

Filenames must stay identical across locale folders so the fallback lookup is a pure path swap:
- `app-main.png`, `app-match-found.png`, `app-notification.png`, `app-party-notification.png`,
  `app-settings.png`, `app-info.png`, `app-allow-bg-activity.png` — Android app screens.
- `desk-main.png`, `desk-qr.png` — Windows desktop app screens.
- `og-cover.png` — generated cover image, not a screenshot (locale-specific OG previews are a
  nice-to-have, not required).
- `android-qr-placeholder.png` — generated QR code, not a manual screenshot; opens the official
  ReAccept listing on Google Play.

Public asset URLs carry a shared `rev` query parameter in the HTML. Bump it whenever an image or
stylesheet is replaced under the same filename so GitHub Pages and browser caches fetch the new
file immediately.

## Publishing

GitHub Pages serves the root of `main` at https://re-accept.com/. Preserve `CNAME` and
`.nojekyll`. Keep the English legal pages in sync with the canonical documents.
Windows downloads use the stable `ReAccept-Setup.exe` release alias. Android links
and the QR code open Google Play. Confirm sitemap submission in Bing Webmaster Tools.

## Landing localization

English is the default at `/`. Locale directories are `de`, `es`, `id`, `pl`, `pt-br`,
`ru`, `tr`, `uk` and `vi`.

Localized copy is maintained in `locales/pages.json`; shared markup lives in `templates/`.
Generated locale pages and `sitemap.xml` are committed so GitHub Pages can serve them without a
build step. After changing copy or templates, regenerate and validate from the landing repository:

```powershell
python scripts/build_locales.py
python scripts/validate_locales.py
```

The validator checks canonical URLs, reciprocal `hreflang`, structured data, page language,
internal links, local assets, and the localized sitemap URL set. English remains hand-maintained
at `/` and `/accept-dota-2-match-from-phone/`; the validator includes both English pages.
