# 🚀 Guide: Deploy a Site from GitHub with Cloudflare

Three ways to publish a site from a GitHub repo with Cloudflare — auto-deploy on every `git push`, free HTTPS,
your own domain:

| Way | Where the site runs | Best for |
| --- | --- | --- |
| **A. Workers (Git integration)** ✅ | Cloudflare Workers static assets | new projects — Cloudflare's recommendation in 2026 |
| **B. Cloudflare Pages** | Cloudflare Pages | existing Pages projects (still fully working) |
| **C. GitHub Pages + Cloudflare DNS** | GitHub Pages, Cloudflare in front | sites already on GitHub Pages |

*Updated December 2026: Workers static assets, Redirect Rules instead of Page Rules, current dashboard labels.*

More Cloudflare guides: [gde-cloudflare-info](https://github.com/zimindev/gde-cloudflare-info) ·
[gde-cloudflare-workers](https://github.com/zimindev/gde-cloudflare-workers) ·
[gde-cloudflare-dns-ssl](https://github.com/zimindev/gde-cloudflare-dns-ssl)

---

## 📝 Requirements

1. **GitHub account** with the site in a repository.
2. **Cloudflare account** (free plan is enough).
3. Your domain **on Cloudflare** (nameservers changed) — see [gde-cloudflare-dns-ssl](https://github.com/zimindev/gde-cloudflare-dns-ssl).

No repo yet?

```bash
git init && git add . && git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/your-repo.git
git push -u origin main
```

---

## A. ✅ Workers with Git integration (recommended)

### 1. Add a Wrangler config to the repo

Plain HTML in the repo root folder `public/`:

```jsonc
// wrangler.jsonc
{
  "name": "my-site",
  "compatibility_date": "2026-12-01",
  "assets": {
    "directory": "./public",
    "not_found_handling": "404-page"        // React/Vue SPA: "single-page-application"
  }
}
```

Built site (React, Vue, Astro…): `"directory": "./dist"` (or `./build`).

Commit and push it.

### 2. Connect the repo

1. [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → create an application → **import a Git repository**.
2. Authorize the **Cloudflare GitHub app** for the repo.
3. Build settings:

   | Field | Plain HTML | Framework |
   | --- | --- | --- |
   | Build command | *(empty)* | `npm run build` |
   | Deploy command | `npx wrangler deploy` | `npx wrangler deploy` |

4. **Deploy.** The site is live at `https://my-site.<your-subdomain>.workers.dev`.

Every push to `main` deploys; other branches get **preview URLs**.

### 3. Custom domain

Worker → **Settings → Domains & Routes → Add → Custom Domain** → `example.com` (and again `www.example.com`).
Cloudflare creates the DNS records and certificate. The hostname must not already have a `CNAME` — delete it first.

Or in `wrangler.jsonc`:

```jsonc
"routes": [
  { "pattern": "example.com", "custom_domain": true },
  { "pattern": "www.example.com", "custom_domain": true }
]
```

Prefer GitHub Actions over the dashboard integration? See
[gde-cloudflare-workers → Deploy from GitHub](https://github.com/zimindev/gde-cloudflare-workers#-deploy-from-github-automatically).

---

## B. Cloudflare Pages (existing projects)

Pages still works; Cloudflare recommends Workers for **new** projects.

1. **Workers & Pages** → create → **Pages** → **Connect to Git** → pick the repo.
2. Build settings:
   * Static HTML: **Framework preset** None, **Build command** empty, **Build output directory** `/` (or `public`)
   * React / Vue / Svelte: **Build command** `npm run build`, **Build output directory** `dist` or `build`
3. **Save and Deploy** → `https://your-project.pages.dev`.
4. Domain: project → **Custom domains** → **Set up a custom domain** → `example.com` / `www.example.com`.

Free limits: 500 builds / month, 20,000 files per site, 25 MiB per file, 100 custom domains per project.

**Move a Pages project to Workers:** add `wrangler.jsonc` with `assets.directory` = your build output, deploy as in **A**,
move the custom domain, then delete the Pages project (`npx wrangler pages project delete <name>`).

---

## C. GitHub Pages behind Cloudflare

The site stays on GitHub Pages; Cloudflare handles DNS (and optionally CDN).

1. Repo → **Settings → Pages** → **Custom domain** → `example.com` → **Save** (do this **before** DNS).
2. Cloudflare **DNS → Records**:

   | Type | Name | Content |
   | --- | --- | --- |
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |
   | AAAA | `@` | `2606:50c0:8000::153` |
   | AAAA | `@` | `2606:50c0:8001::153` |
   | AAAA | `@` | `2606:50c0:8002::153` |
   | AAAA | `@` | `2606:50c0:8003::153` |
   | CNAME | `www` | `yourusername.github.io` (no repo name) |

3. Start with **DNS only** ⚪ so GitHub can issue its certificate. When **Enforce HTTPS** becomes available in
   Settings → Pages (can take up to 24 h), tick it.
4. Optional: switch records to **Proxied** 🟠 for Cloudflare CDN — then set **SSL/TLS → Full (strict)**,
   never Flexible.

---

## 🔁 Redirects: `www` → root, HTTP → HTTPS

**Page Rules are legacy** — use the new rules:

* **HTTP → HTTPS:** **SSL/TLS → Edge Certificates → Always Use HTTPS** ✅
* **www → root:** **Rules → Overview → Create rule → Redirect Rule**

  | Field | Value |
  | --- | --- |
  | When incoming requests match | Wildcard pattern |
  | Request URL | `https://www.example.com/*` |
  | Target URL | `https://example.com/${1}` |
  | Status code | 301, **Preserve query string** ✅ |

  The `www` record must exist and be **proxied** 🟠 (for Workers custom domains it is).

---

## ✅ Verify

```bash
curl -sI https://example.com | head -5               # HTTP/2 200
curl -sI https://www.example.com | grep -i location  # → https://example.com/
curl -sI http://example.com | grep -i location       # → https://example.com/
```

Push a change and watch the new deploy in **Workers & Pages → your project → Deployments**.

---

## 📚 More info

* Workers static assets: [developers.cloudflare.com/workers/static-assets](https://developers.cloudflare.com/workers/static-assets/)
* Workers custom domains: [developers.cloudflare.com/workers/configuration/routing/custom-domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
* Pages: [developers.cloudflare.com/pages](https://developers.cloudflare.com/pages/)
* Migrate Pages → Workers: [developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/)
* GitHub Pages custom domain: [docs.github.com/…/managing-a-custom-domain-for-your-github-pages-site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
* Redirect Rules: [developers.cloudflare.com/rules/url-forwarding/single-redirects](https://developers.cloudflare.com/rules/url-forwarding/single-redirects/)
