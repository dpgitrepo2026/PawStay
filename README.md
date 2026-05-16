# 🐾 PawStay — Pet Care Marketplace

A full-featured pet care marketplace prototype with owner, sitter, and admin flows.

## Pages

| Page | File | Description |
|------|------|-------------|
| Landing Page | `index.html` | Marketing site with hero, services, reviews & signup |
| App Prototype | `app.html` | Interactive mobile prototype (owner + sitter + admin) |
| Admin Panel | `admin.html` | Full desktop admin dashboard |

## Live Demo

Deployed via GitHub Pages: `https://<your-username>.github.io/pawstay/`

## Deploy to GitHub Pages (step by step)

### 1. Create a GitHub repo
1. Go to [github.com](https://github.com) → click **New repository**
2. Name it `pawstay`
3. Set it to **Public**
4. Click **Create repository**

### 2. Upload the files
**Option A — Via GitHub web UI (no terminal needed)**
1. In your new repo, click **Add file → Upload files**
2. Drag all 3 HTML files into the upload area
3. Also drag `README.md`
4. Click **Commit changes**

**Option B — Via Git terminal**
```bash
git init
git add .
git commit -m "Initial PawStay site"
git branch -M main
git remote add origin https://github.com/<your-username>/pawstay.git
git push -u origin main
```

### 3. Enable GitHub Pages
1. Go to your repo → **Settings** tab
2. Scroll to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Set branch to `main`, folder to `/ (root)`
5. Click **Save**

### 4. Your site is live!
Wait ~60 seconds, then visit:
```
https://<your-username>.github.io/pawstay/
```

## Services Offered (v2)
- 🏠 Boarding
- 🛋️ House Sitting
- 🌅 Drop-in Visits
- ☀️ Doggy Daycare
- 🐕 Dog Walking *(new)*
- ✂️ Grooming *(new)*
- 🚗 Vet Transport *(new)*
- 🏅 Pet Training *(new)*
- 🏥 Vet Services *(new)*

## Tech Stack
- Pure HTML, CSS, JavaScript — zero dependencies
- No build step required
- Works on all modern browsers
- Mobile-first design

## Next Steps
- [ ] Connect to a backend (Supabase recommended)
- [ ] Add real authentication
- [ ] Integrate Stripe for payments
- [ ] Add push notifications
