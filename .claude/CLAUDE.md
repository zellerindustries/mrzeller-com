# Hans Zeller personal site

Minimal static Italian site (`lang="it"`) built with `@minimaz/sitekit`: an "In arrivo" index and a link-in-bio page. No JS, no forms, no `src/scripts/`.

## Structure

- `src/pages/`: `index.html`, `linkinbio.html` (its own `linkinbio/linkinbio.css`, linked directly).
- `src/public/`: `robots.txt` (blocks AI crawlers), `sitemap.xml` (`/`, `/linkinbio`), `.well-known/security.txt`, images under `assets/`, committed bootstrap-icons fonts in `fonts/`.
- JSON-LD exists on `linkinbio.html` only. There is no CSP `<meta>`.

## Known issues

- bootstrap-icons fonts are both committed in `src/public/fonts/` and copied from `node_modules` via `externals`; one source should go.

## Scope

@SCOPE.md
