# teru-web

Public website of Teru, the ERP (Enterprise Resource Planning system) for agricultural input distributors, owned by DELROS E.A.S. — https://teru.com.py

Plain static site: one HTML page, no framework, no build step. The ERP's code lives in its own repository and nothing here depends on it.

## Folders

- `site/` — everything that is published. This is the only folder GitHub Pages serves.
- `docs/` — private notes, kept on the developer's PC only (ignored by git).
- `.github/workflows/publicar-sitio.yml` — publishes `site/` to GitHub Pages on every push to `main`.

## Working on it

Open the folder in VS Code, right-click `site/index.html` → **Show Preview** (Live Preview extension).

## Contact

The page's contact button opens contacto@teru.com.py, an alias of admin@teru.com.py in Google Workspace.

## Hosting

GitHub Pages, published by the workflow in `.github/workflows/publicar-sitio.yml` (Settings > Pages > Source: GitHub Actions; custom domain `teru.com.py`).
The DNS (Domain Name System) of teru.com.py is on Cloudflare: four A records for the apex domain to GitHub Pages' addresses, and `www` as a CNAME to `ingdanielluna.github.io`, all set to "DNS only".
