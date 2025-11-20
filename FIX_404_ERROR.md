# Fix 404 Error - Step by Step Guide

## The Issue
Your repository `https://github.com/nileshjadhav/portfolio` doesn't exist yet, which is why you're getting a 404 error.

## Solution: Create Repository and Push Code

### Step 1: Create the Repository on GitHub
1. Go to: https://github.com/new
2. Repository name: `portfolio`
3. Make sure it's set to **Public** (required for free GitHub Pages)
4. **DO NOT** check "Initialize with README" (we already have files)
5. Click **"Create repository"**

### Step 2: After Creating, Run These Commands:

```bash
git remote remove origin
git remote add origin https://github.com/nileshjadhav/portfolio.git
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to: https://github.com/nileshjadhav/portfolio/settings/pages
2. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
3. Click **Save**

### Step 4: Wait 2-5 Minutes
GitHub Pages takes a few minutes to deploy. After that, your site will be live at:
**https://nileshjadhav.github.io/portfolio/**

## Troubleshooting

### If you still get 404 after following above steps:
1. **Check repository is Public**: Settings → scroll down → make sure it's Public
2. **Verify branch name**: Make sure GitHub Pages is set to `main` branch (not `master`)
3. **Check index.html exists**: Your `index.html` should be in the root directory
4. **Wait longer**: Sometimes it takes 10-15 minutes for first deployment
5. **Clear browser cache**: Try opening in incognito/private mode

### Verify Files Are Pushed:
Go to: https://github.com/nileshjadhav/portfolio
You should see:
- ✅ index.html
- ✅ styles.css
- ✅ script.js
- ✅ README.md
- ✅ All other files

If files are missing, run:
```bash
git add .
git commit -m "Add all files"
git push
```

---

**Your Portfolio Link (once set up):**
🌐 https://nileshjadhav.github.io/portfolio/

