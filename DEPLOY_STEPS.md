# Simple Deployment Guide - Your App to busconnect.com

This guide will help you deploy your localhost app to your custom domain. **No changes to your app code needed!**

---

## Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. **Repository name**: `busconnect` (or any name you like)
3. **Description**: "Campus Bus Route Optimization"
4. Make it **Public** ✅ (required for free GitHub Pages)
5. **DO NOT** check any boxes (no README, no .gitignore, no license)
6. Click **Create repository**

---

## Step 2: Push Your Code to GitHub

Open your terminal/command prompt in your project folder (`C:\Users\juju\Desktop\cbapp`)

Run these commands **one by one**:

```bash
# Initialize git (if not already done)
git init

# Add all your files
git add .

# Commit your code
git commit -m "Initial commit: Campus Bus app"

# Rename branch to main
git branch -M main

# Add your GitHub repository (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/busconnect.git

# Push to GitHub
git push -u origin main
```

**Important**: Replace `YOUR_USERNAME` with your actual GitHub username!

**Example**: If your username is `johndoe`, the command would be:
```bash
git remote add origin https://github.com/johndoe/busconnect.git
```

---

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub (the one you just created)
2. Click **Settings** (top menu bar)
3. Click **Pages** (left sidebar, under "Code and automation")
4. Under **Source**, select **GitHub Actions** (not "Deploy from a branch")
5. That's it! No need to click save

---

## Step 4: Wait for First Deployment

1. Click the **Actions** tab in your repository
2. You'll see "Deploy to GitHub Pages" workflow running
3. Wait 2-5 minutes for it to complete
4. When you see a green checkmark ✅, it's done!

---

## Step 5: Set Up Your Custom Domain (busconnect.com)

### 5a. Update CNAME File (if needed)

The CNAME file is already created with `busconnect.com`. 

**If you want www.busconnect.com instead**, I can update it. Otherwise, it's ready!

### 5b. Configure DNS at Your Domain Provider

Go to where you bought your domain (GoDaddy, Namecheap, etc.) and add these DNS records:

**For busconnect.com (without www):**

Add these 4 A records:
```
Type: A
Name: @
Value: 185.199.108.153

Type: A
Name: @
Value: 185.199.109.153

Type: A
Name: @
Value: 185.199.110.153

Type: A
Name: @
Value: 185.199.111.153
```

**OR if you want www.busconnect.com:**

Add this CNAME record:
```
Type: CNAME
Name: www
Value: YOUR_USERNAME.github.io
```

(Replace YOUR_USERNAME with your GitHub username)

### 5c. Add Domain in GitHub

1. Go to your repository → **Settings** → **Pages**
2. Under **Custom domain**, type: `busconnect.com`
3. Check **Enforce HTTPS** ✅
4. Click **Save**

---

## Step 6: Wait and Test

1. **Wait 1-2 hours** for DNS to propagate (can take up to 24 hours)
2. Visit `https://busconnect.com` in your browser
3. Your app should be there! 🎉

---

## That's It!

Your app is now live at `busconnect.com` - the exact same app that was running on localhost!

---

## Troubleshooting

**If the website doesn't load:**
- Wait longer (DNS can take time)
- Check GitHub Actions tab - make sure deployment succeeded
- Verify DNS records are correct at your domain provider
- Make sure repository is Public

**If you see errors:**
- Check the Actions tab for error messages
- Make sure you pushed all files (including .github folder)

---

## Summary

1. ✅ Create GitHub repo named `busconnect`
2. ✅ Push your code
3. ✅ Enable GitHub Pages (GitHub Actions)
4. ✅ Wait for deployment
5. ✅ Add DNS records at domain provider
6. ✅ Add domain in GitHub Pages settings
7. ✅ Wait for DNS propagation
8. ✅ Visit busconnect.com!

Your app will automatically update every time you push new code to GitHub!

