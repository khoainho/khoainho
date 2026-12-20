# khoainho.com

Personal website of Khoa Nguyen: a travel photo gallery, a short bio, and links to find me elsewhere.

**Live site:** https://www.khoainho.com

## About

A single-page site with no build step and no dependencies to install.

- **One file.** Everything lives in `index.html` (HTML, CSS and JavaScript). The photos and the favicon are embedded in the file as base64 data, so the page has no separate image files to manage.
- **Gallery.** A justified-row photo grid that adapts to screen size, with a click-to-enlarge lightbox (arrow keys and swipe-friendly buttons to move between photos).
- **Light and dark mode.** Follows the system setting by default, with a toggle in the nav bar. The choice is remembered in the browser.
- **Font.** [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk) from Google Fonts, with a system font fallback.

## Repo contents

| File | Purpose |
| --- | --- |
| `index.html` | The whole site |
| `CNAME` | Tells GitHub Pages to serve the site at `www.khoainho.com` (created automatically when the custom domain is set) |
| `favicon.svg`, `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png` | Optional standalone favicon files. The same icon is already embedded in `index.html`. |
| `README.md` | This file |

## Running it locally

No tools needed. Open `index.html` in a browser.

To preview it the way it is served, run a local server from this folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Updating the site

1. Edit `index.html`, or replace it with a new version.
2. Commit and push to `main` (or use **Add file → Upload files** on GitHub).
3. GitHub Pages republishes automatically, usually within a minute or two.

### Adding or removing a photo

Each photo is a `<li>` in the gallery list with an `--ar` value (its width divided by its height, such as `4/3`) and a caption. Photos are base64-encoded JPEGs, resized to about 1300 px on the long edge at quality ~72 to keep the page light. Copy an existing `<li>` as a template.

## Hosting

- **Host:** GitHub Pages, deployed from the `main` branch, root folder.
- **Domain:** registered at Squarespace.
- **DNS:** a `CNAME` record for `www` points to `khoainho.github.io`. The bare domain `khoainho.com` forwards to `www.khoainho.com` through Squarespace.
- **HTTPS:** enabled under **Settings → Pages → Enforce HTTPS** once GitHub has issued the certificate.

## Credits

- Photos and site content: © Khoa Nguyen. All rights reserved. Please don't reuse the photos without asking.
- Typeface: Hanken Grotesk, licensed under the SIL Open Font License.
