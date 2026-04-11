# GitHub Pages Deployment Guide

## Quick Setup Instructions

### Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `sfc` (or `snoqualmie-fsc`)
3. Description: `Snoqualmie Figure Skating Club Website`
4. Set to **Public** (required for free GitHub Pages)
5. **DO NOT** initialize with README, .gitignore, or license
6. Click "Create repository"

### Step 2: Push to GitHub

After creating the repository, run these commands in your terminal:

```bash
cd /Users/gregorykaplin/dev/sfc
git remote add origin https://github.com/YOUR_USERNAME/sfc.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click "Settings" tab
3. Click "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Select branch: **main**
6. Select folder: **/ (root)**
7. Click "Save"

### Step 4: Access Your Site

Your site will be available at:

```
https://YOUR_USERNAME.github.io/sfc/
```

It may take a few minutes for the site to be deployed.

## Alternative: Automated Setup

If you have GitHub CLI installed, run:

```bash
gh repo create sfc --public --source=. --remote=origin --push
gh repo view --web
```

Then enable GitHub Pages in Settings.

## Custom Domain (Optional)

To use a custom domain like `snoqualmiefsc.com`:

1. In GitHub Pages settings, add your custom domain
2. In your domain registrar's DNS settings, add:
   - CNAME record: `www` pointing to `YOUR_USERNAME.github.io`
   - A records pointing to GitHub's IPs:
     - 185.199.108.153
     - 185.199.109.153
     - 185.199.110.153
     - 185.199.111.153

## Troubleshooting

### Links not working?

If you're using a repository name other than your username, update links:

- Change `/` to `/sfc/` in all href attributes
- Or use relative paths

### Images not loading?

Make sure image paths are relative: `assets/images/...` not `/assets/images/...`

## Update the Website

To make changes:

```bash
# Make your edits
git add .
git commit -m "Description of changes"
git push
```

Changes will be live in 1-2 minutes.

---

**Current Status:** ✅ Files committed locally, ready to push to GitHub
