# Deployment Guide - GitHub Pages

This guide will help you deploy your Campus Bus Route Optimization app to GitHub Pages.

## Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the **+** icon in the top right → **New repository**
3. Name your repository (e.g., `campus-bus-optimization`)
4. Choose **Public** (required for free GitHub Pages)
5. **Don't** initialize with README, .gitignore, or license (we already have these)
6. Click **Create repository**

## Step 2: Push Your Code to GitHub

If you haven't initialized git yet:

```bash
git init
git add .
git commit -m "Initial commit: Campus Bus Route Optimization app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual GitHub username and repository name.

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top menu)
3. Scroll down to **Pages** (left sidebar)
4. Under **Source**, select **GitHub Actions**
5. The workflow will automatically deploy when you push to `main` branch

## Step 4: Access Your Website

After the first deployment (usually takes 2-3 minutes):

Your website will be available at:
```
https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/
```

For example:
- If your username is `johndoe` and repo is `campus-bus-optimization`
- Your site will be at: `https://johndoe.github.io/campus-bus-optimization/`

## Automatic Deployment

Every time you push code to the `main` branch, GitHub Actions will:
1. Build your Flutter web app
2. Deploy it to GitHub Pages automatically
3. Your site will update within a few minutes

## Manual Deployment

You can also trigger deployment manually:
1. Go to **Actions** tab in your repository
2. Select **Deploy to GitHub Pages** workflow
3. Click **Run workflow** → **Run workflow**

## Troubleshooting

### Build Fails
- Check the **Actions** tab for error messages
- Make sure all dependencies are in `pubspec.yaml`
- Ensure Flutter version is compatible

### Site Not Loading
- Wait 2-3 minutes after deployment
- Check if GitHub Pages is enabled in Settings
- Verify the workflow completed successfully in Actions tab

### 404 Errors
- Make sure the base href in the workflow matches your repository name
- Clear browser cache and try again

## Custom Domain (Optional)

If you have a custom domain:
1. Add a `CNAME` file in the `web` folder with your domain
2. Update your domain's DNS settings
3. Enable custom domain in GitHub Pages settings

## Notes

- The first deployment may take 5-10 minutes
- Subsequent deployments are usually faster (2-3 minutes)
- GitHub Pages is free for public repositories
- Your site will be accessible worldwide

