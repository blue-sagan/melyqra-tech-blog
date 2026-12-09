# Melyqra Tech Journal

Official editorial site for Melyqra Tech: practical guides on software, AI automation, hospitality technology, payments, CRM and digital growth.

## Preview locally
Open index.html or run `python -m http.server 8000`.

## Publish on GitHub Pages
1. Open **Settings → Pages**.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. The workflow at `.github/workflows/pages.yml` runs content and SEO checks on pushes and pull requests. The production site is hosted on Cloudflare Pages at https://blog.melyqratech.site/. The Pages project is configured with this repository and `main` as its production branch.
4. Check the Pages section for the published URL.

Live URL: https://blog.melyqratech.site/

## Files
- `index.html`: responsive journal homepage, search and category filters.
- `articles/`: six original, practical articles.
- `assets/`: visual system and client-side filtering.
- `sitemap.xml`, `robots.txt`, `feed.xml`: discovery and syndication.
- `.github/workflows/pages.yml`: validation and Pages deployment.

This standalone repository does not modify Melyqra's existing Cloudflare-hosted company website. Articles are educational and avoid guarantees or unsupported product claims.

Melyqra Tech · https://melyqratech.site/ · support@melyqratech.site