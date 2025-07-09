# 🚀 Guide: Deploy from GitHub to Cloudflare Pages (Workers)

## ⚙️ What we’ll do

* ✅ Set up a GitHub repository with your site or Worker code
* ✅ Connect GitHub to Cloudflare Pages
* ✅ Configure build settings
* ✅ Deploy automatically on `git push`
* ✅ Link your custom domain (with free HTTPS)

---

## 📝 Requirements

1. **GitHub account** (with a repo for your site or Worker).
2. **Cloudflare account** (free tier is enough).
3. Your domain name (registered anywhere, e.g. Namecheap, GoDaddy, etc).
4. Your code already pushed to a GitHub repo.

---

## 🔧 Step 1. Prepare your GitHub repository

If you don’t have a repo yet:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/your-repo.git
git push -u origin main
```

✅ Ensure your code is on GitHub.

---

## 🌐 Step 2. Create a new Cloudflare Pages project

1. Log into your Cloudflare dashboard.
2. Click **Pages** in the sidebar.
3. Click **Create a project**.
4. Connect your GitHub account and select your repo.

---

## ⚙️ Step 3. Configure build settings

* For static HTML/CSS/JS:

  * **Framework preset**: None
  * **Build command**: (leave empty)
  * **Output directory**: `.` (or `dist`, `build` etc.)

* For React / Vue / Svelte:

  * **Build command**: `npm run build`
  * **Output directory**: `dist` or `build`

Click **Save and Deploy**.

---

## 🚀 Step 4. Trigger your first deploy

Cloudflare Pages will:

✅ Clone your GitHub repo
✅ Run the build
✅ Deploy it

You’ll see:

```
✅ Deployment successful!
```

Accessible at:

```
https://your-project.pages.dev
```

---

## 🔄 Step 5. Automatic deploys on `git push`

Change something locally:

```bash
echo "<h1>Hello from Cloudflare!</h1>" > index.html
git add index.html
git commit -m "Update homepage"
git push
```

Pages will auto-redeploy in \~30 sec.

---

## 🌍 Step 6. Point your domain to Cloudflare Pages

### 📝 6.1. Add your domain to Cloudflare

1. In your Cloudflare dashboard, go to **Websites**.
2. Click **Add a site**, enter your domain (e.g. `mywebsite.com`).
3. Cloudflare will scan DNS records.

✅ Change your domain registrar’s **nameservers** to Cloudflare’s (you’ll see instructions like):

```
Change:
ns1.your-registrar.com
ns2.your-registrar.com
To:
abby.ns.cloudflare.com
hank.ns.cloudflare.com
```

This usually propagates in 5-30 min.

---

### ⚙️ 6.2. Connect your domain to your Pages project

1. Go to your **Pages project** in Cloudflare.
2. Click **Custom domains** → **Set up a domain**.
3. Enter `mywebsite.com` or `www.mywebsite.com`.

---

### 🧭 6.3. Update DNS records

Cloudflare will automatically create:

| Type  | Name | Target                 |
| ----- | ---- | ---------------------- |
| CNAME | www  | your-project.pages.dev |

✅ If you want **root domain** (`mywebsite.com`), you may see instructions to create a CNAME flattening or an A record (depends on your config).

---

### 🔒 6.4. Wait for DNS to propagate & HTTPS to issue

You’ll see a status like:

```
Pending
```

then:

```
Active
SSL: Active
```

This usually takes **a few minutes**.

---

## ✅ Step 7. Verify everything

Check your site on your domain:

```bash
open https://mywebsite.com
open https://www.mywebsite.com
```

✅ Secure (lock icon) should appear, meaning HTTPS is active.

---

## 🚀 Bonus: Force HTTPS & redirect `www` → root (or vice versa)

In **Cloudflare Dashboard > SSL/TLS > Edge Certificates**:

* Toggle **Always Use HTTPS** ✅
* Optionally set **Automatic HTTPS Rewrites** ✅

In **Page Rules**, you can create:

* Redirect `http://` → `https://`
* Redirect `www.mywebsite.com` → `mywebsite.com`

Example:

| URL pattern                   | Setting                                          |
| ----------------------------- | ------------------------------------------------ |
| `http://*mywebsite.com/*`     | Forwarding URL 301 to `https://mywebsite.com/$2` |
| `https://www.mywebsite.com/*` | Forwarding URL 301 to `https://mywebsite.com/$1` |

---

✅ That’s it — your site is now auto-deployed from GitHub to Cloudflare Pages, secured with HTTPS, and running on your own domain.
