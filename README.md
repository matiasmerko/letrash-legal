# letrash-legal

The public information and legal website for **Letrash**, an Albanian multiplayer card game for mobile. It holds the privacy policy, the terms of service and the support page. The site is in Albanian.

Published with GitHub Pages at <https://matiasmerko.github.io/letrash-legal/>.

| Page | Path | URL |
| --- | --- | --- |
| Home | `index.html` | `/letrash-legal/` |
| Privacy policy | `privacy/index.html` | `/letrash-legal/privacy/` |
| Terms of service | `terms/index.html` | `/letrash-legal/terms/` |
| Contact and support | `support/index.html` | `/letrash-legal/support/` |
| Account deletion | `support/index.html#fshirja` | `/letrash-legal/support/#fshirja` |

Operator: Franc Lule. Contact: rrenash.al@gmail.com.

## Structure

The site is plain HTML and CSS. There is no JavaScript, no build step, no external fonts or scripts, no analytics and no cookies. Every link is relative, so the site works under the `/letrash-legal/` path without changes.

```
index.html, privacy/, terms/, support/   pages
assets/style.css                         styles
assets/logo-480.jpg, logo-96.jpg         logo copies used by the pages
assets/favicon-32.png, icon-192.png,
assets/apple-touch-icon.png              icons
.nojekyll                                serve files as they are (no Jekyll)
```

The original artwork, `assets/logo.png`, is kept locally and excluded from Git (see `.gitignore`). To regenerate the copies after a logo change (macOS):

```sh
cd assets
sips -Z 480 -s format jpeg -s formatOptions 85 logo.png --out logo-480.jpg
sips -Z 96  -s format jpeg -s formatOptions 88 logo.png --out logo-96.jpg
sips -Z 32  logo.png --out favicon-32.png
sips -Z 180 logo.png --out apple-touch-icon.png
sips -Z 192 logo.png --out icon-192.png
```

## Editing the legal pages

- Describe only what the app actually does. Check the frontend and backend before changing a statement about data, retention or account deletion.
- Update the "Përditësuar së fundi" date (both the visible text and the `datetime` attribute) whenever a document's content changes.
- The account deletion steps on the support page follow the app's screens (Opsionet → Fshi Llogarinë). Update them when that flow changes.

## Local preview

The pages use folder URLs (`privacy/`), so preview them through a local server rather than opening the files directly:

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

## Publishing

Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.
