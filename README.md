# SETYA

Public research and software directory for dwijayuda. The site is plain HTML and CSS, with no build dependencies, analytics, or external asset requests.

## Publishing

1. Verify setya.org in GitHub account Settings > Pages. Keep the exact TXT challenge from GitHub in DNS.
2. In this repository's Settings > Pages select Deploy from a branch, main, / (root). Set custom domain to www.setya.org before adding its DNS record. Enable Enforce HTTPS once available.
3. In Cloudflare, export existing DNS records before importing new entries. Preserve mail, TXT, NS and unrelated records. Review conflicts at the apex and www. Use DNS-only mode initially.
4. The FRT subdomain is a separate migration: audit existing Pages routes and base paths, set frt.setya.org in that repository's Pages settings, then create a DNS-only CNAME frt -> dwijayuda.github.io. Verify its deployment and HTTPS. Do not add records for unpublished projects.
5. Check apex redirect, main site, project links, CSS, mobile layout and HTTPS. Existing FRT path links should be retested when the account custom domain changes. No FRT source or release changes are included here.

## Local preview

Run python -m http.server 8000 from the repository root, and open http://localhost:8000/.

The portfolio describes public repository purposes, not release certifications. See each repository for current status and licensing.
