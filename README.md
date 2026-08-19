# InvestItNow — Static Site

Plain HTML/CSS site for [investitnow.co](https://www.investitnow.co). Same delivery pattern as [hotchilianalytics-site](https://github.com/hotchilianalytics/hotchilianalytics-site) — no build step, GitHub Pages from `main`.

## Structure

```
index.html      # Single-page site
style.css       # Stylesheet
404.html        # GitHub Pages 404
CNAME           # www.investitnow.co
sitemap.xml
robots.txt
assets/         # Logo + product screenshot
```

## Local preview

```bash
cd investitnow-site
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy to GitHub Pages

### 1. Create repo and push

```bash
cd investitnow-site
git init
git add .
git commit -m "Initial static site — replace Webflow with GitHub Pages"
git branch -M main
git remote add origin git@github.com:hotchilianalytics/investitnow-site.git
git push -u origin main
```

Create the repo `hotchilianalytics/investitnow-site` on GitHub first (empty, no README).

### 2. Enable GitHub Pages

1. Repo **Settings → Pages**
2. **Source:** Deploy from branch
3. **Branch:** `main` / `/ (root)`
4. Save — site will be at `https://hotchilianalytics.github.io/investitnow-site/` until DNS cutover

### 3. DNS cutover (registrar: Google Domains / Squarespace)

| Record | Type | Value |
|--------|------|-------|
| `www` | CNAME | `hotchilianalytics.github.io` |
| `@` (apex) | A | `185.199.108.153` |
| `@` (apex) | A | `185.199.109.153` |
| `@` (apex) | A | `185.199.110.153` |
| `@` (apex) | A | `185.199.111.153` |

Remove old Webflow records (`www` → `cdn.webflow.com`, apex A → `198.202.211.1`).

### 4. Finalize

1. In GitHub Pages settings, wait for DNS check on `www.investitnow.co`
2. Enable **Enforce HTTPS** once the certificate issues (can take up to 24h)
3. Unpublish/cancel the Webflow site after verifying the new site

## Content sections

- **Hero** — Split positioning: retail signals + Planck Capital research teaser
- **Signals** — SPY/SHV In-and-Out, Telegram + Substack
- **Planck Capital** — Coming-soon research collaboration (no performance, no IB details)
- **Contact** — mailto + parent company link
- **Footer** — investment disclaimer

## License

Site content © HotChili Analytics, LLC.
