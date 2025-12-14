# Quick Start - Deploy to GitHub Pages

Follow these simple steps to get your website live:

## Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `campus-bus-optimization` (or any name you prefer)
3. Make it **Public** (required for free GitHub Pages)
4. **Don't** check any boxes (README, .gitignore, license)
5. Click **Create repository**

## Step 2: Push Your Code

Open terminal in your project folder and run:

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Campus Bus Route Optimization"

# Rename branch to main
git branch -M main

# Add your GitHub repository (replace with your actual URL)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git push -u origin main
```

**Replace:**
- `YOUR_USERNAME` with your GitHub username
- `YOUR_REPO_NAME` with your repository name

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top menu)
3. Click **Pages** (left sidebar)
4. Under **Source**, select **GitHub Actions**
5. Save (if there's a save button)

## Step 4: Wait for Deployment

1. Go to **Actions** tab in your repository
2. You'll see "Deploy to GitHub Pages" workflow running
3. Wait 2-5 minutes for it to complete
4. When it's done, you'll see a green checkmark ✅

## Step 5: Access Your Website

Your website will be live at:
```
https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/
```

**Example:**
- Username: `johndoe`
- Repo: `campus-bus-optimization`
- URL: `https://johndoe.github.io/campus-bus-optimization/`

## That's It! 🎉

Your app is now live on the internet! Every time you push code to GitHub, it will automatically update your website.

## Need Help?

- Check the **Actions** tab if deployment fails
- See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed troubleshooting
- Make sure your repository is **Public** (not Private)

