# DNS cutover — investitnow.co

GitHub Pages is enabled on `hotchilianalytics/investitnow-site` with custom domain `www.investitnow.co` (see repo `CNAME`).

## Operator steps (Google Domains / Squarespace)

1. Sign in to the domain host for **investitnow.co**
2. Open DNS settings
3. **Remove** Webflow records:
   - `www` CNAME → `cdn.webflow.com`
   - `@` A → `198.202.211.1` (Webflow apex)
4. **Add** GitHub Pages records:

| Record | Type | Value |
|--------|------|-------|
| `www` | CNAME | `hotchilianalytics.github.io` |
| `@` (apex) | A | `185.199.108.153` |
| `@` (apex) | A | `185.199.109.153` |
| `@` (apex) | A | `185.199.110.153` |
| `@` (apex) | A | `185.199.111.153` |

5. Wait for propagation (often 5–60 minutes; up to 24h)
6. In GitHub repo **Settings → Pages**, confirm custom domain check passes for `www.investitnow.co`
7. Enable **Enforce HTTPS** once the certificate is issued
8. Unpublish / cancel the old Webflow project

## Verification

```bash
# www should CNAME to hotchilianalytics.github.io (not cdn.webflow.com)
dig www.investitnow.co CNAME +short

# After cutover
curl -I https://www.investitnow.co/
curl -I https://hotchilianalytics.github.io/investitnow-site/
```

## Pre-cutover preview

GitHub Pages **301-redirects** `hotchilianalytics.github.io/investitnow-site/` to
`http://www.investitnow.co/`. Until DNS is cut over, that redirect lands on the old
Webflow host (404). After DNS points to GitHub, both URLs will serve the new site.

Until then, preview locally:

```bash
cd investitnow-site && python3 -m http.server 8080
```
