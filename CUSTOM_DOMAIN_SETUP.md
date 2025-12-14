# Custom Domain Setup - busconnect.com

This guide will help you set up your custom domain `busconnect.com` with GitHub Pages.

## Step 1: Repository Name

Since you're using a custom domain, you can name your repository anything:
- **Recommended**: `busconnect` or `busconnect-app`
- The repository name won't affect your website URL since you're using a custom domain

## Step 2: Configure DNS Settings

You need to configure your domain's DNS records. The method depends on your domain provider:

### Option A: Apex Domain (busconnect.com)

If you want `busconnect.com` (without www):

1. **Add DNS Records** in your domain provider:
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

### Option B: Subdomain (www.busconnect.com)

If you want `www.busconnect.com`:

1. **Add DNS Record**:
   ```
   Type: CNAME
   Name: www
   Value: YOUR_USERNAME.github.io
   ```

### Option C: Both (Recommended)

Support both `busconnect.com` and `www.busconnect.com`:

1. **For www subdomain** (CNAME):
   ```
   Type: CNAME
   Name: www
   Value: YOUR_USERNAME.github.io
   ```

2. **For apex domain** (A records):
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

## Step 3: Update CNAME File

I've already created `web/CNAME` with `busconnect.com`. 

**If you want www instead**, update it to:
```
www.busconnect.com
```

**If you want both**, you can only use one in CNAME. GitHub will automatically redirect the other.

## Step 4: Enable Custom Domain in GitHub

1. Push your code to GitHub (with the CNAME file)
2. Go to your repository → **Settings** → **Pages**
3. Under **Custom domain**, enter: `busconnect.com`
4. Check **Enforce HTTPS** (recommended)
5. Wait for DNS to propagate (can take up to 24 hours, usually 1-2 hours)

## Step 5: Verify DNS

After setting up DNS, verify it's working:

1. Go to your repository → **Settings** → **Pages**
2. You should see a green checkmark ✅ next to your domain
3. If you see a warning, wait a bit longer for DNS propagation

## Common Domain Providers

### Namecheap
- Go to **Domain List** → **Manage** → **Advanced DNS**
- Add the A records or CNAME as shown above

### GoDaddy
- Go to **DNS Management**
- Add the records in **DNS Records** section

### Google Domains
- Go to **DNS** → **Custom resource records**
- Add the records

### Cloudflare
- Go to **DNS** → **Records**
- Add the records (note: Cloudflare has specific requirements)

## Testing

Once DNS propagates:
- Visit `http://busconnect.com` (or `https://busconnect.com` if HTTPS is enabled)
- Your Flutter app should load!

## Troubleshooting

### Domain not working?
- Wait 1-24 hours for DNS propagation
- Check DNS records are correct
- Verify CNAME file is in `web/` folder
- Check GitHub Pages settings show your domain

### HTTPS not working?
- Enable **Enforce HTTPS** in GitHub Pages settings
- Wait for SSL certificate (usually automatic, takes a few minutes)

### Both www and non-www?
- GitHub automatically redirects one to the other
- Choose which one you prefer in the CNAME file

## Notes

- DNS changes can take up to 24 hours to propagate globally
- The CNAME file must be in the `web/` folder (already done)
- GitHub provides free SSL certificates automatically
- Your site will work on both `http://` and `https://` (HTTPS recommended)

## Quick Checklist

- [ ] Repository created and code pushed
- [ ] DNS records added to domain provider
- [ ] CNAME file updated (if needed)
- [ ] Custom domain entered in GitHub Pages settings
- [ ] Wait for DNS propagation
- [ ] Test your domain!

