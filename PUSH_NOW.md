# Push Your Code Now

## ✅ Credentials Cleared - Ready to Push!

I've cleared the old cached credentials. Now you need to push manually to enter your credentials.

## Steps to Push:

### Option 1: Push with Personal Access Token (Recommended)

1. **Create a Personal Access Token:**
   - Go to: https://github.com/settings/tokens
   - Click "Generate new token (classic)"
   - Name: "Portfolio Push"
   - Expiration: 90 days (or your preference)
   - Select scope: ✅ **repo** (check this box)
   - Click "Generate token"
   - **COPY THE TOKEN** (you won't see it again!)

2. **Push using the token:**
   Open PowerShell or Git Bash in `E:\IIT` and run:
   ```bash
   git push -u origin main
   ```
   
   When prompted:
   - **Username**: `nileshjadhavmanorama`
   - **Password**: Paste your Personal Access Token (not your GitHub password)

### Option 2: Use GitHub Desktop

1. Download: https://desktop.github.com/
2. Sign in with `nileshjadhavmanorama` account
3. File → Add Local Repository → Select `E:\IIT`
4. Click "Publish repository"
5. Make sure it's **Public**
6. Click "Publish repository"

### Option 3: Use SSH (If you have SSH keys set up)

```bash
git remote set-url origin git@github.com:nileshjadhavmanorama/portfolio.git
git push -u origin main
```

---

## After Successful Push:

1. **Enable GitHub Pages:**
   - Go to: https://github.com/nileshjadhavmanorama/portfolio/settings/pages
   - Under **Source**, select:
     - Branch: `main`
     - Folder: `/ (root)`
   - Click **Save**

2. **Wait 2-5 minutes** for GitHub Pages to deploy

3. **Your Portfolio Will Be Live At:**
   🌐 **https://nileshjadhavmanorama.github.io/portfolio/**

---

**Repository:** https://github.com/nileshjadhavmanorama/portfolio

