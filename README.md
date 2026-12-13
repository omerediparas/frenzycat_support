# FrenzyCat support site

Three static pages for the App Store submission. No build step, no
dependencies - plain HTML.

## Files

| File | Used for |
| --- | --- |
| index.html | App Store Connect **Support URL** field |
| privacy.html | App Store Connect **Privacy Policy URL** field |
| terms.html | linked from the paywall and the support page |

## Upload to github.io

Pick ONE of the two standard options:

1. **User site**: push these files to a repo named
   `<your-username>.github.io` (root). The pages then live at
   `https://<your-username>.github.io/` (index), `.../privacy.html`,
   `.../terms.html`.
2. **Project site**: push to any repo (e.g. `frenzycat-support`),
   enable Pages in repo Settings (branch `main`, root). The pages then
   live at `https://<your-username>.github.io/frenzycat-support/`.

All links BETWEEN the three pages are relative, so either layout works
without editing the HTML.

## Paste into App Store Connect

- Support URL: `https://<your-username>.github.io/<repo-path>/`
- Privacy Policy URL: `https://<your-username>.github.io/<repo-path>/privacy.html`

Apple requires both fields; the Marketing URL is optional.

## Before you go live - check these two things

1. **Support email**: the pages (and the app's contact button) use
   `hello@catplay.app`. If you have not set up that mailbox yet, either create
   it or search-and-replace the address in all three HTML files.
2. **The app's in-app links**: the app currently points its paywall
   legal links at `https://catplay.app/privacy` and
   `https://catplay.app/terms` (fictional hosts). Once these pages are
   live, tell me the final URL and I will ship an app update that
   repoints those links and syncs the in-app legal text (the hosted
   pages already carry the corrected real-billing wording; the in-app
   copies still say "does not yet charge real money" and need the same
   fix).
