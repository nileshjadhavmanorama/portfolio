# Quick Push Commands

Based on your git config, your username appears to be: **nileshjadhavmanorama**

## Steps to Push to GitHub:

### 1. Create Repository on GitHub First
- Go to https://github.com/new
- Create a new repository (make it Public)
- Name it something like: `portfolio` or `nilesh-portfolio`

### 2. Then Run These Commands:

Replace `YOUR_REPO_NAME` with your actual repository name:

```bash
git remote add origin https://github.com/nileshjadhavmanorama/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

### Example:
If your repository is named `portfolio`:
```bash
git remote add origin https://github.com/nileshjadhavmanorama/portfolio.git
git branch -M main
git push -u origin main
```

### 3. Enable GitHub Pages:
- Go to your repository → Settings → Pages
- Select branch: `main`, folder: `/ (root)`
- Save

### 4. Your site will be live at:
```
https://nileshjadhavmanorama.github.io/YOUR_REPO_NAME/
```

---

**Note:** If your GitHub username is different from `nileshjadhavmanorama`, replace it in the commands above with your actual GitHub username.

