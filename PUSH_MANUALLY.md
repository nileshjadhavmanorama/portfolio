# Push Your Code Manually

## Quick Push Instructions

Since there might be an authentication issue, here's how to push manually:

### Method 1: Command Line (Recommended)

1. Open PowerShell or Git Bash in your project folder (`E:\IIT`)

2. Run these commands one by one:

```bash
git remote add origin https://github.com/nileshjadhavmanorama/portfolio.git
git branch -M main
git push -u origin main
```

3. When prompted:
   - **Username**: `nileshjadhavmanorama`
   - **Password**: Use a **Personal Access Token** (not your GitHub password)
   
   To create a token:
   - Go to: https://github.com/settings/tokens
   - Click "Generate new token (classic)"
   - Name it: "Portfolio Push"
   - Select scope: `repo` (check the box)
   - Click "Generate token"
   - Copy the token and use it as your password

### Method 2: GitHub Desktop

1. Download GitHub Desktop: https://desktop.github.com/
2. Sign in with your GitHub account
3. File → Add Local Repository
4. Select `E:\IIT`
5. Click "Publish repository"
6. Make sure it's set to Public
7. Click "Publish repository"

### Method 3: Verify Repository First

1. Go to: https://github.com/nileshjadhavmanorama/portfolio
2. Make sure you can see the repository (even if empty)
3. If you see a 404, the repository doesn't exist - create it first

## After Pushing Successfully:

1. Go to: https://github.com/nileshjadhavmanorama/portfolio/settings/pages
2. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
3. Click **Save**

4. Wait 2-5 minutes, then visit:
   **https://nileshjadhavmanorama.github.io/portfolio/**

---

**Your Portfolio Link (once deployed):**
🌐 https://nileshjadhavmanorama.github.io/portfolio/

