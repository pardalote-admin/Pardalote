# pardaloteventures.com

Company website for Pardalote Ventures LLC. Plain HTML and CSS, no build step.

| File | Purpose |
| --- | --- |
| `index.html` | Home page |
| `privacy.html`, `terms.html` | Legal pages |
| `styles.css` | All styling |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Browser tab and phone home-screen icons |
| `og-image.png` | Preview image shown when the link is shared |
| `brand/` | Logo files (see below) |
| `CNAME` | Tells GitHub Pages to serve the site at pardaloteventures.com |

## Hosting on GitHub Pages (free)

1. Create a public repository (e.g. `pardalote-site`) and upload these files.
2. Repository **Settings → Pages**: Source = *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. At VentraIP, DNS for pardaloteventures.com:
   - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www` → `<your-github-username>.github.io`
   - Remove any old `A`/`AAAA` records for `@` and `www` that point to VentraIP hosting.
   - Leave email (`MX`, `TXT`) records alone.
4. Back in **Settings → Pages**, enter `pardaloteventures.com` as the custom domain and tick **Enforce HTTPS** once the certificate is issued (can take up to 24h).

## Logo files (`brand/`)

The mark: scattered white spots (the pardalote's plumage, and the many products tested) with one yellow spot (the one that proves itself).

| File | Use |
| --- | --- |
| `pardalote-icon.svg` / `-512.png` / `-1024.png` | Main square icon |
| `pardalote-icon-round.svg` / `-round-1024.png` | Social media and marketplace profile pictures |
| `pardalote-icon-light.svg` | Light version for documents and invoices |
| `pardalote-logo-horizontal.svg` / `.png` | Icon + name on one line, for light backgrounds |
| `pardalote-logo-horizontal-white.svg` / `.png` | Same, for dark backgrounds |
| `pardalote-logo-stacked.svg` / `-white.svg` | Icon + name on two lines |

Colours: ink `#14130f`, pardalote yellow `#f3b811`, white `#ffffff`. Wordmark font: Sora SemiBold (outlined in the SVGs, so no font install needed).
