# pardaloteventures.com

Company website for Pardalote Ventures LLC. Plain HTML and CSS, no build step.

| File | Purpose |
| --- | --- |
| `index.html` | Home page |
| `privacy.html`, `terms.html` | Legal pages |
| `styles.css` | All styling |
| `favicon.svg` | Logo mark and browser icon |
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
