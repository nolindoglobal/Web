# NOLINDO GLOBAL website

Static website for PT. NOLINDO GLOBAL INTERNASIONAL.

## Pages

- `index.html` — product, company, FAQ, and quote enquiry information.
- `blog.html` — company story and sourcing information.
- `thank-you.html` — enquiry confirmation page.
- `404.html` — not-found page for static hosts that support this convention.

## Search indexing

- `robots.txt` allows crawling of public pages and points crawlers to `sitemap.xml`.
- `sitemap.xml` currently lists the homepage and company story. Add a URL there when a new canonical public page is published; do not include utility or confirmation pages.
- `thank-you.html` is disallowed in `robots.txt` so it is not intended as a search landing page. For a strict no-index guarantee, the host should also serve an `X-Robots-Tag: noindex` header for that URL (robots exclusions alone do not guarantee removal from search results).

## Deployment notes

This repository contains static HTML and assets. Hosting-specific response headers (for example CSP, HSTS, and cache policy) must be configured at the actual hosting/CDN layer; do not assume an Apache or Netlify configuration applies until the host is confirmed.

## Validation

After deployment, validate the public site with Lighthouse/PageSpeed Insights, a mobile viewport, and an accessibility checker. Source changes alone cannot establish real-world performance scores or confirm that deployment completed.
