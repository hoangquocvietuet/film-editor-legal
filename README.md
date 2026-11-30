# Legal pages

Static site with the privacy policy, terms of use and support pages for the Film Editor app, in English and Vietnamese.

## Pages

| Path | Language | Page |
| --- | --- | --- |
| `index.html` | en | hub |
| `privacy/index.html` | en | privacy policy |
| `terms/index.html` | en | terms of use |
| `support/index.html` | en | support and FAQ |
| `vi/privacy/index.html` | vi | chính sách quyền riêng tư |
| `vi/terms/index.html` | vi | điều khoản sử dụng |
| `vi/support/index.html` | vi | hỗ trợ |

Published with GitHub Pages from the repository root, so the live pages sit at
`hoangquocvietuet.github.io/film-editor-legal/privacy/` and so on. Every link is relative so the
pages work under that subpath.

## Rules this site keeps

- No JavaScript, analytics, cookies, external fonts or CDNs. One local `style.css`.
- External links go to apple.com only: the Standard EULA, Apple's privacy policy, the refund page.
- Readable on a phone, in light and dark mode, at large text sizes.
- Each page names the app exactly once, in the header brand link.
- Privacy and terms carry the effective date 2026-12-01.

## Editing

- App name: replace the header brand text on each of the seven pages when the App Store name is final.
- Contact: replace `hoangquocvietuet@gmail.com`, including the `mailto:` links.
- Effective date: update the visible date and the `datetime` attribute together.
- Prices and product identifiers are deliberately absent; the paywall in the app is the source of truth.

## Checks before publishing

- A search for remote hosts finds apple.com links only; there are no other remote references.
- Validate the pages as HTML5, for example with validator.w3.org, and open each one at phone width.
- Open the folder in any static file server (or open `index.html` directly) and click every link.
- After the first deploy, load the privacy and support URLs without a login from a phone on cellular,
  then use those two URLs in App Store Connect.
