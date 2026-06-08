# retirementanchor-www

Public marketing site for RetirementAnchor. Single-file static site served
by GitHub Pages.

## Files

- `index.html` — the entire site, inline CSS, no build step
- `icon.svg` — favicon (also embedded in the page `<head>`)
- `CNAME` — custom domain GitHub Pages will serve
- `robots.txt`, `sitemap.xml` — SEO basics

## Local preview

```
cd retirementanchor-www
python -m http.server 5173
# open http://localhost:5173
```

## Deploying to GitHub Pages

Pages is configured to serve from `main` / root. No workflow is required —
GitHub builds and deploys on every push to `main`.

1. Push to `main`.
2. In the repo: **Settings → Pages → Source: `main`, Folder: `/ (root)`**.
3. Wait ~60 seconds for the first build.
4. Visit `https://<owner>.github.io/retirementanchor-www/`.

## Pointing the custom domain

`CNAME` is already in the repo with `retirementanchor.com`. To activate:

1. At your DNS registrar, add records pointing the apex (and `www`) to
   GitHub Pages:

   ```
   A       @     185.199.108.153
   A       @     185.199.109.153
   A       @     185.199.110.153
   A       @     185.199.111.153
   AAAA    @     2606:50c0:8000::153
   AAAA    @     2606:50c0:8001::153
   AAAA    @     2606:50c0:8002::153
   AAAA    @     2606:50c0:8003::153
   CNAME   www   <owner>.github.io
   ```

2. In the repo: **Settings → Pages → Custom domain: `retirementanchor.com`**.
3. Tick **Enforce HTTPS** once GitHub issues the certificate (usually within
   24 hours of DNS propagation).

## Brand

Colors and fonts mirror the MVP client in
[`VelvetSphinx/RetirementAnchor`](https://github.com/VelvetSphinx/RetirementAnchor):
- Navy `#0B1F3A`, Teal `#0D7F7F`, Gold `#C9972B`
- Playfair Display (display), DM Sans (body), DM Mono (eyebrow / mono)
