# EdifyPDF — Legal pages

Public Privacy Policy and Terms & Conditions for **EdifyPDF** (KK Innovation Labs).

This repo is separate from the private app source so GitHub Pages can stay free.

## Pages

| Page | File |
|------|------|
| Home (redirect) | [index.html](index.html) |
| Privacy Policy | [privacy.html](privacy.html) |
| Terms & Conditions | [terms.html](terms.html) |

## App identity

- Android package name: `com.kkinnovationlabs.edifypdf`
- Support: `support.kklabs@gmail.com`

## Enable GitHub Pages

1. Push to the branch GitHub Pages deploys from (usually `main`).
2. GitHub → **Settings** → **Pages** → confirm branch/folder.
3. Open:
   - https://kamran-pervez.github.io/pdfapp-legal/privacy.html
   - https://kamran-pervez.github.io/pdfapp-legal/terms.html

Release/store builds pick up Pages content on the next cold start only if the
app already links these URLs (it does). After editing legal HTML, **push this
repo** so the live pages update.

## App wiring

- Privacy: `https://kamran-pervez.github.io/pdfapp-legal/privacy.html`
- Terms: `https://kamran-pervez.github.io/pdfapp-legal/terms.html`
- Support: `support.kklabs@gmail.com`
