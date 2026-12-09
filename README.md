# EdifyPDF — Legal pages

Public Privacy Policy and Terms & Conditions for **EdifyPDF** (KK Innovation Labs).

This repo is separate from the private app source so GitHub Pages can stay free.

**Repository:** [kkinnovationlabs/edifypdf-legal](https://github.com/kkinnovationlabs/edifypdf-legal)

## Pages

| Page | File |
|------|------|
| Home (redirect) | [index.html](index.html) |
| Privacy Policy | [privacy.html](privacy.html) |
| Terms & Conditions | [terms.html](terms.html) |

## App identity

- Android package name: `com.kkinnovationlabs.edifypdf`
- Support: `support.kklabs@gmail.com`

## Live GitHub Pages

Deployed from the Pages-configured branch (usually `main`):

- Privacy: https://kkinnovationlabs.github.io/edifypdf-legal/privacy.html
- Terms: https://kkinnovationlabs.github.io/edifypdf-legal/terms.html

## Enable / verify GitHub Pages

1. Push to the branch GitHub Pages deploys from (usually `main`).
2. GitHub → **Settings** → **Pages** → confirm branch/folder.
3. Open the live URLs above and confirm they load.

Release/store builds open these URLs from the app. After editing legal HTML,
**push this repo** (and merge to the Pages branch) so the live pages update.

## App wiring

The Flutter app reads these constants from `AppStoreLinks`:

- Privacy: `https://kkinnovationlabs.github.io/edifypdf-legal/privacy.html`
- Terms: `https://kkinnovationlabs.github.io/edifypdf-legal/terms.html`
- Support: `support.kklabs@gmail.com`
