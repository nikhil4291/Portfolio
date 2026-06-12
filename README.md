# Nikhil Kumar — Portfolio

Personal portfolio website built in the style of [connect-pranav.github.io/Portfolio](https://connect-pranav.github.io/Portfolio/) — deep purple + gold theme.

## Pages

| Page | URL |
|------|-----|
| Home | `index.html` |
| About | `about.html` |
| Impact | `impact.html` |
| Awards | `awards.html` |
| Projects | `projects.html` |
| Tools | `tools.html` |
| Resume | `resume.html` |
| WorkX | `workx.html` |

## 🚀 Deploy to GitHub Pages (5 steps)

### Step 1 — Create a GitHub account
Go to [github.com](https://github.com) and sign up if you don't have one.

### Step 2 — Create a new repository
1. Click the **+** button → **New repository**
2. Name it: `Portfolio` (exactly, capital P)
3. Set to **Public**
4. Do NOT check "Add a README" — leave it empty
5. Click **Create repository**

### Step 3 — Upload your files
**Option A — GitHub web interface (easiest):**
1. On your new empty repo page, click **uploading an existing file**
2. Drag and drop ALL files from this folder (including the `.github` folder contents)
3. Important: also upload `Resume__Nikhil_Kumar.pdf` to the root
4. Commit with message: `Initial portfolio deploy`

**Option B — Git command line:**
```bash
cd /path/to/nikhil-portfolio
git init
git add .
git commit -m "Initial portfolio deploy"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/Portfolio.git
git push -u origin main
```

### Step 4 — Enable GitHub Pages
1. Go to your repository → **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **GitHub Actions**
3. The workflow will auto-trigger and deploy

### Step 5 — Your live URL
Your portfolio will be live at:
```
https://YOUR_GITHUB_USERNAME.github.io/Portfolio/
```

It usually goes live within 2–3 minutes of the first push.

## Adding your profile photo
Upload a file named `profile.jpg` (or `profile.png`) to the root of the repo, then update `index.html` to replace the `.monogram` div with:
```html
<img src="profile.jpg" alt="Nikhil Kumar" style="width:110px;height:110px;border-radius:50%;object-fit:cover;border:2px solid var(--gold);">
```

## Updating content
All pages are plain HTML — open any `.html` file and edit the text directly. Push changes to `main` and GitHub Actions will redeploy automatically.
