# SFI Cooch Behar District Committee — Official Website

Official digital portal for the **Students' Federation of India (SFI), Cooch Behar District Committee**, West Bengal, India.

- **Slogan:** পড়ো, লড়ো, পাল্টাও। (*Study. Struggle. Transform.*)
- **Principles:** স্বাধীনতা · গণতন্ত্র · সমাজতন্ত্র (*Independence · Democracy · Socialism*)
- **Design Inspiration:** [SFI West Bengal State Committee (`sficec.in/state/west-bengal`)](https://www.sficec.in/state/west-bengal)
- **Official Facebook:** [facebook.com/Sficoochbehar](https://www.facebook.com/Sficoochbehar/)
- **Official Instagram:** [instagram.com/sficoochbehar_official](https://www.instagram.com/sficoochbehar_official/)
- **Hosting:** GitHub Pages (Free)
- **CMS:** Decap CMS integrated with GitHub (Free, real publishing workflow)

---

## 1. Folder Structure

```text
sfi-cooch-behar-website/
├── index.html                    # Homepage
├── about.html                    # About SFI & Cooch Behar District Committee
├── news.html                     # Searchable, filterable digital newspaper archive
├── article.html                  # Individual article reader (?slug=...)
├── organisation.html             # District, Local, College Units & Representatives
├── leadership.html               # District Secretary, President & committee roster
├── gallery.html                  # Categorized photo gallery with lightbox viewer
├── contact.html                  # Clickable phone, WhatsApp & official links
├── 404.html                      # Custom 404 page
├── .nojekyll                     # Ensures GitHub Pages serves /admin cleanly
├── robots.txt                    # Disallows search indexing of /admin/
├── sitemap.xml                   # Starter SEO sitemap
├── assets/
│   ├── css/main.css              # Editorial red/white/black responsive design system
│   ├── css/admin-preview.css     # Decap CMS preview styling
│   ├── js/                       # Vanilla JS modules (zero paid frameworks)
│   └── images/                   # SVG emblem, favicon, pattern, uploads/
├── content/                      # All CMS-managed JSON content collections
│   ├── settings/site.json
│   ├── leadership/leadership.json
│   ├── organisation/structure.json
│   ├── announcements/announcements.json
│   ├── campaigns/campaigns.json
│   ├── gallery/gallery.json
│   └── news/
│       ├── index.json            # Auto-rebuilt by GitHub Actions on every push
│       └── welcome-digital-portal.json
├── admin/
│   ├── index.html                # Decap CMS admin dashboard
│   └── config.yml                # GitHub backend & collection definitions
├── .github/
│   ├── scripts/build-news-index.mjs
│   └── workflows/build-news-index.yml
└── integrations/
    ├── cloudflare-worker/
    │   ├── decap-oauth-worker.js # Free GitHub OAuth proxy for Decap CMS
    │   ├── facebook-worker.js    # Secure Meta Graph API proxy
    │   └── wrangler.toml
    └── github-actions/
        └── fetch-facebook-feed.yml
```

---

## 2. Deploy on GitHub Pages (Free)

1. **Create a GitHub account** (if you don't already have one) at [github.com](https://github.com).
2. **Create a new public repository**, for example `sfi-coochbehar-website`.
3. **Upload all files** from this folder into the repository root (preserving the exact folder structure, including `.github/` and `.nojekyll`).
   - Using Git CLI:
     ```bash
     git init
     git add .
     git commit -m "Initial commit: SFI Cooch Behar official portal"
     git branch -M main
     git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO_NAME>.git
     git push -u origin main
     ```
4. **Enable GitHub Pages:**
   - Open your repository → **Settings** → **Pages**.
   - Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
   - Select Branch: `main`, Folder: `/ (root)`, then click **Save**.
5. **Enable GitHub Actions write permission** (needed so `content/news/index.json` auto-updates whenever an article is published):
   - Go to **Settings** → **Actions** → **General** → **Workflow permissions**.
   - Select **Read and write permissions** and click **Save**.
6. Your live site will appear at `https://<YOUR_USERNAME>.github.io/<YOUR_REPO_NAME>/` within 1–2 minutes.
7. Update `sitemap.xml` and `admin/config.yml` by replacing `YOUR_GITHUB_USERNAME` and `YOUR_REPO_NAME`.

---

## 3. Set Up Decap CMS Admin Dashboard (Real Publishing, Zero HTML Editing)

Because GitHub Pages serves static files only, GitHub login for Decap CMS needs a small free **OAuth proxy**. The easiest free option is Cloudflare Workers (100,000 free requests/day).

### Step A — Create a GitHub OAuth App
1. Go to GitHub → **Settings** → **Developer settings** → **OAuth Apps** → **New OAuth App**.
2. Fill in:
   - **Application name:** `SFI Cooch Behar CMS`
   - **Homepage URL:** `https://<YOUR_USERNAME>.github.io/<YOUR_REPO_NAME>`
   - **Authorization callback URL:** `https://<your-oauth-worker>.workers.dev/callback` *(you'll get this URL in Step B)*
3. Save and copy your **Client ID** and generate a **Client Secret**. **Never commit the Client Secret to GitHub.**

### Step B — Deploy the Free OAuth Proxy on Cloudflare Workers
1. Create a free account at [dash.cloudflare.com](https://dash.cloudflare.com).
2. Create a new **Worker** named e.g. `sfi-cb-cms-auth`.
3. Paste the code from `integrations/cloudflare-worker/decap-oauth-worker.js` and deploy.
4. Go to Worker **Settings** → **Variables and Secrets** and add **encrypted secrets**:
   - `GITHUB_CLIENT_ID` = your GitHub OAuth App Client ID
   - `GITHUB_CLIENT_SECRET` = your GitHub OAuth App Client Secret
5. Copy the Worker URL (e.g. `https://sfi-cb-cms-auth.<subdomain>.workers.dev`).
6. Ensure your GitHub OAuth App callback URL matches `https://sfi-cb-cms-auth.<subdomain>.workers.dev/callback`.

### Step C — Connect `admin/config.yml`
Update these lines in `admin/config.yml`:
```yaml
backend:
  name: github
  repo: YOUR_USERNAME/YOUR_REPO_NAME
  branch: main
  base_url: https://sfi-cb-cms-auth.<subdomain>.workers.dev
  auth_endpoint: auth
```
Commit and push `admin/config.yml`.

### Step D — Manage Administrator Access
- Access to `/admin/` is secured by **GitHub authentication**.
- Only GitHub accounts added under **Repository → Settings → Collaborators** can sign in and publish content.
- To revoke someone's admin access, remove them from Collaborators.

---

## 4. Publishing News, Photos & Updates

1. Visit `https://<YOUR_USERNAME>.github.io/<YOUR_REPO_NAME>/admin/`.
2. Click **Login with GitHub** and authorize.
3. Choose any collection:
   - **News & Reports:** Create Bengali/English articles, upload featured & in-article photos, choose categories, mark **Featured**, or save as **Draft** (drafts stay hidden from the public site).
   - **Photo Gallery:** Upload photographs and assign a category. They automatically appear with lightbox viewing.
   - **Announcements:** Add urgent district notices shown in the top ticker and homepage.
   - **Campaigns:** Update featured campaigns.
   - **District Leadership:** Update office bearers, phone numbers, WhatsApp links, and optional photos.
   - **Organisational Structure:** Add Local Committees, College Units, and Student Representatives.
4. When you click **Publish**, Decap CMS commits your JSON/images to GitHub. Within ~30 seconds, the GitHub Action (`.github/workflows/build-news-index.yml`) rebuilds `content/news/index.json`, and GitHub Pages deploys the updated site automatically.

---

## 5. Automatic Facebook Feed Configuration

The homepage section **LATEST FROM FACEBOOK** supports three genuine Meta-backed modes (configured in `content/settings/site.json` → `facebook_integration.mode`):

### Mode 1: `plugin` (Default — Active Out of the Box)
- Uses the **official Meta Facebook Page Plugin** (`connect.facebook.net/en_US/sdk.js#xfbml=1&version=v21.0`).
- **Pros:** 100% free, zero API keys/tokens required, updates automatically whenever a post is published on `https://www.facebook.com/Sficoochbehar/`.
- **Limitations:** Styled by Meta inside an iframe; some browsers with strict tracking protection or ad blockers may block the embed. When blocked, the site automatically displays a clean fallback card with a **View All on Facebook** button.

### Mode 2: `api` (Custom Editorial Cards via Cloudflare Worker)
Use this if you want native website cards with photo, excerpt, date, and link:
1. Create a Meta App at [developers.facebook.com](https://developers.facebook.com).
2. Obtain the numeric **Page ID** for `facebook.com/Sficoochbehar` and a **Page Access Token** with `pages_read_engagement` permission (requires being an admin of the Facebook Page; Meta App Review may be required for public/production access).
3. Deploy `integrations/cloudflare-worker/facebook-worker.js` to Cloudflare Workers.
4. Add secrets in Cloudflare (**never in GitHub**):
   - `FB_PAGE_ID`
   - `FB_PAGE_ACCESS_TOKEN`
   - `ALLOWED_ORIGIN` (e.g. `https://<YOUR_USERNAME>.github.io`)
5. Set `"mode": "api"` and `"api_endpoint": "https://<your-fb-worker>.workers.dev"` in `content/settings/site.json`.

### Mode 3: `json` (Scheduled GitHub Action Sync)
1. Copy `integrations/github-actions/fetch-facebook-feed.yml` into `.github/workflows/fetch-facebook-feed.yml`.
2. Add `FB_PAGE_ID` and `FB_PAGE_ACCESS_TOKEN` inside **GitHub Repository → Settings → Secrets and variables → Actions**.
3. Set `"mode": "json"` in `content/settings/site.json`.
4. The workflow fetches the latest 6 posts every 6 hours into `content/facebook/posts.json`.

**Important Meta API Limitations:**
- Meta does **not** allow unauthenticated scraping or client-side API calls without a valid Page Access Token.
- Long-lived Page Access Tokens must be generated by a Page admin and monitored if permissions/app modes change.
- Never place `FB_PAGE_ACCESS_TOKEN` in HTML, frontend JS, or public repository files.

---

## 6. Local Preview & Testing

To preview locally (required so `fetch()` works for JSON files):
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000` in your browser.

---

## 7. Credits

**Designed & Developed by Rounak Adhikary**
