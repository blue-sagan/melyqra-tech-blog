# Melyqra Tech Journal

The official editorial journal of **Melyqra Tech**, covering practical software, AI automation, hospitality systems, payment integrations, CRM and digital growth.

## Live website

**https://blog.melyqratech.site/**

Hosted on Cloudflare Pages in the MELYQRA Cloudflare account. The custom domain is active and its DNS CNAME points to the Pages project.

## Repository contents

- `index.html` — responsive journal homepage, search and topic filters.
- `articles/` — six original, practical articles.
- `assets/` — shared visual system and client-side filtering.
- `sitemap.xml`, `robots.txt`, `feed.xml` — search discovery and RSS syndication.
- `.github/workflows/pages.yml` — automated content and SEO validation on pushes and pull requests.

## Local preview

Open `index.html` or run:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Production deployment

The initial production release was uploaded to the Cloudflare Pages project `melyqra-tech-journal`. Its production branch is `main`, and the project source is associated with this repository.

The GitHub Actions workflow validates the site but does not deploy it. Confirm every future change in Cloudflare Pages → `melyqra-tech-journal` → Deployments before treating it as live. Git-triggered Cloudflare builds have not yet been verified; if they do not appear after a push, reconnect the repository in Cloudflare Pages or run a new direct upload.

## SEO and editorial standards

Each article has a unique title, description, canonical URL, Open Graph metadata and Article structured data. The sitemap and RSS feed list the six published articles. Content is educational, practical and conservative: recommendations should be checked against each organisation's security, legal, budget and operational requirements. No guaranteed results or invented testimonials are used.

## Maintainer

Melyqra Tech · https://melyqratech.site/ · support@melyqratech.site
