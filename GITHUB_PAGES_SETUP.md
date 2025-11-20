# GitHub Pages Setup Guide

Your portfolio is ready to be deployed to GitHub Pages! Follow these steps:

## Step 1: Create a GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name your repository (e.g., `portfolio` or `nilesh-jadhav-portfolio`)
5. Make it **Public** (required for free GitHub Pages)
6. **DO NOT** initialize with README, .gitignore, or license (we already have these)
7. Click "Create repository"

## Step 2: Connect Your Local Repository to GitHub

After creating the repository, GitHub will show you commands. Use these commands in your terminal:

```bash
# Add your GitHub repository as remote (replace YOUR_USERNAME and YOUR_REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Rename branch to main (if needed)
git branch -M main

# Push your code to GitHub
git push -u origin main
```

**Example:**
If your username is `nileshjadhav` and repository name is `portfolio`, the command would be:
```bash
git remote add origin https://github.com/nileshjadhav/portfolio.git
git branch -M main
git push -u origin main
```

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on **Settings** (top menu)
3. Scroll down to **Pages** in the left sidebar
4. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**

## Step 4: Access Your Live Site

After a few minutes, your site will be live at:
```
https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/
```

**Example:**
```
https://nileshjadhav.github.io/portfolio/
```

## Step 5: Custom Domain (Optional)

If you have a custom domain:
1. In GitHub Pages settings, enter your custom domain
2. Update your domain's DNS records as instructed by GitHub

## Updating Your Site

Whenever you make changes:

```bash
git add .
git commit -m "Your commit message"
git push
```

Your changes will be live on GitHub Pages within a few minutes!

## Troubleshooting

- **Site not loading?** Wait 5-10 minutes after enabling Pages
- **404 Error?** Make sure your main HTML file is named `index.html` (it is!)
- **Changes not showing?** Clear your browser cache or wait a few minutes

---

**Note:** Your portfolio includes:
✅ Dark mode toggle
✅ Responsive design
✅ Dynamic Unsplash images
✅ Smooth animations
✅ All sections ready for customization

Good luck with your portfolio! 🚀

