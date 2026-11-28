## Hosting security headers checklist

The production host for `nolindoglobal.com` is not identified in this repository, so host-specific header files are intentionally not added: files such as Netlify `_headers` or Apache `.htaccess` have no effect on other hosting platforms and may be misleading.

Configure the following at the active hosting provider or CDN, and verify the actual response headers after deployment:

- `Strict-Transport-Security: max-age=31536000` (enable `includeSubDomains` only after confirming every subdomain supports HTTPS).
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `X-Frame-Options: DENY` or an equivalent `frame-ancestors 'none'` Content Security Policy directive if the site is not intended to be embedded.
- A Content Security Policy that explicitly permits the site's actual resources, including the form provider, WhatsApp links, and Google Fonts if retained. Test in report-only mode before enforcing it to avoid breaking the enquiry form.
- Long-lived caching for versioned/static image assets; use short or revalidated caching for HTML.

Do not deploy a guessed CSP or HSTS policy without checking the actual host, dependencies, and subdomains. Re-test the homepage and inquiry form after each policy change.
