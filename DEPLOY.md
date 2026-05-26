# Deployment Guide - GitHub + Custom Domain

Complete step-by-step guide to deploy your portfolio website live.

## 📦 Prerequisites

- GitHub account (free at github.com)
- Domain name (GoDaddy, Namecheap, etc.)
- Hosting platform (Netlify recommended - free tier)
- Git installed on your computer

## 🚀 Step-by-Step Deployment

### Phase 1: Prepare Your Files

1. **Verify file structure**
   ```
   website/
   ├── index.html
   ├── styles.css
   ├── script.js
   ├── README.md
   ├── QUICKSTART.md
   ├── DEPLOY.md (this file)
   └── .gitignore
   ```

2. **Final customizations**
   - Update all contact information
   - Replace email and phone numbers
   - Add your professional photo
   - Review all content for errors

---

### Phase 2: GitHub Repository Setup

#### A. Create GitHub Account
1. Visit https://github.com
2. Click "Sign up"
3. Fill in email, password, username
4. Verify email address
5. Complete setup

#### B. Create New Repository
1. Click "+" in top-right corner
2. Select "New repository"
3. Repository name: `portfolio` or `your-portfolio`
4. Description: "Professional Ecommerce VA Portfolio"
5. Choose "Public" (required for free GitHub Pages)
6. Check "Add a README file"
7. Click "Create repository"

#### C. Upload Your Files

**Option 1: Using Git Command Line**

1. **Download and install Git** (if not already installed)
   - Windows: https://git-scm.com/download/win
   - Mac: https://git-scm.com/download/mac
   - Linux: `sudo apt install git`

2. **Open Terminal/Command Prompt**
   - Windows: Press `Win + R`, type `cmd`, press Enter
   - Mac: Press `Cmd + Space`, type `terminal`, press Enter
   - Linux: Open your terminal

3. **Navigate to your website folder**
   ```bash
   cd C:\Users\YourName\Desktop\protofilo\website
   ```

4. **Initialize git and add files**
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   ```

5. **Add remote repository**
   ```bash
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
   ```

6. **Push to GitHub**
   ```bash
   git push -u origin main
   ```

**Option 2: Using GitHub Web Interface**

1. On your repository page, click "Add file" → "Upload files"
2. Drag and drop your HTML, CSS, JS files
3. Click "Commit changes"
4. Files will be uploaded

---

### Phase 3: Deploy with Netlify (Recommended)

#### A. Create Netlify Account
1. Go to https://netlify.com
2. Click "Sign up"
3. Choose "Sign up with GitHub"
4. Authorize Netlify to access your GitHub

#### B. Create New Site
1. Click "New site from Git"
2. Choose GitHub as your Git provider
3. Select your `portfolio` repository
4. Configure build settings:
   - **Build command:** (leave blank)
   - **Publish directory:** `.` or `/`
5. Click "Deploy site"

#### C. Netlify Auto Deployment
- Netlify is now live! 🎉
- Every time you push to GitHub, it auto-deploys
- You'll get a URL like: `https://your-site-123.netlify.app`

---

### Phase 4: Add Custom Domain

#### A. Purchase Domain

1. **Choose registrar:**
   - GoDaddy: https://godaddy.com
   - Namecheap: https://namecheap.com
   - Domain.com: https://domain.com
   - Google Domains: https://domains.google

2. **Search and purchase:**
   - Search for your desired domain (e.g., muhammadkamran.com)
   - Add to cart
   - Complete purchase
   - Choose basic DNS (don't pay extra)

#### B. Connect Domain to Netlify

1. **In Netlify Dashboard:**
   - Go to your site
   - Click on "Site settings"
   - Select "Domains" → "Domain management"
   - Click "Add custom domain"
   - Enter your domain: `yourdomain.com`
   - Click "Verify"

2. **Netlify will show nameservers:**
   ```
   NS nameserver-1.netlify.com
   NS nameserver-2.netlify.com
   NS nameserver-3.netlify.com
   NS nameserver-4.netlify.com
   ```

3. **Update nameservers at registrar:**
   - Log into your registrar (GoDaddy, etc.)
   - Find "Nameservers" or DNS settings
   - Replace with Netlify nameservers above
   - Save changes

4. **Wait for DNS propagation:**
   - This takes 24-48 hours
   - Check status at: https://mxtoolbox.com/
   - Once propagated, your site is live!

#### Alternative: Point Domain to Netlify (if registrar doesn't support nameserver changes)

1. Create `_redirects` file in your website folder:
   ```
   /* /index.html 200
   ```

2. Add CNAME record pointing to Netlify:
   - Netlify generates a CNAME during setup
   - Add this to your registrar's DNS records

---

### Phase 5: SSL Certificate (HTTPS)

✅ **Netlify automatically provides free SSL certificates**

- Your site will have green lock 🔒
- HTTPS is enabled automatically
- No additional configuration needed

---

### Phase 6: Verification & Testing

#### A. Check Everything Works

- [ ] Visit your custom domain in browser
- [ ] Test all navigation links
- [ ] Click all buttons and verify behavior
- [ ] Fill out contact form
- [ ] Test on mobile (responsive check)
- [ ] Verify all images load
- [ ] Check footer links

#### B. Cross-Browser Testing

Test on:
- [ ] Chrome
- [ ] Firefox
- [ ] Safari (if Mac user)
- [ ] Edge
- [ ] Mobile Safari (if iPhone)
- [ ] Chrome Mobile (if Android)

#### C. Performance Check

1. **Google PageSpeed Insights**
   - Go to: https://pagespeed.web.dev
   - Enter your domain
   - Check performance score
   - Optimize if needed

2. **Test DNS**
   - Go to: https://mxtoolbox.com
   - Check DNS records
   - Verify nameservers updated

---

### Phase 7: Make Updates (After Deployment)

#### To Update Your Website:

1. **Edit files locally**
   ```bash
   # Make changes to HTML, CSS, or JS
   # Save files
   ```

2. **Upload to GitHub**
   ```bash
   git add .
   git commit -m "Updated portfolio information"
   git push origin main
   ```

3. **Netlify Auto-Deploys**
   - Automatically rebuilds and deploys
   - Changes live in 1-2 minutes
   - Check Netlify deploy log to confirm

---

## 🛠 Troubleshooting

### Domain Not Resolving

**Problem:** Domain shows "Server not found"
**Solution:**
1. Clear browser cache (Ctrl+Shift+Del)
2. Wait 24-48 hours for DNS propagation
3. Check nameservers updated at registrar
4. Verify in Netlify domain settings

### Site Shows 404 Error

**Problem:** Getting 404 error after deployment
**Solution:**
1. In Netlify, create `_redirects` file:
   ```
   /* /index.html 200
   ```
2. Redeploy the site
3. Try again in browser

### Links Not Working

**Problem:** Navigation links broken
**Solution:**
1. Check that all section IDs match href values
2. Ensure no typos in anchor tags
3. Clear browser cache
4. Hard refresh (Ctrl+F5)

### Email Form Not Working

**Problem:** Contact form not submitting
**Solution:**
1. Use FormSpree service instead:
   - Go to: https://formspree.io
   - Create account
   - Get your form endpoint
   - Update HTML action attribute

2. Or use Netlify Forms:
   - Add `netlify` attribute to form
   - Netlify receives submissions automatically

### SSL Not Working (HTTPS)

**Problem:** Still showing insecure
**Solution:**
1. Wait 24-48 hours (automatic)
2. Force HTTPS in Netlify settings
3. Clear browser cache
4. Hard refresh

---

## 📊 SEO Optimization

After deployment, register with search engines:

### 1. Google Search Console
1. Go to https://search.google.com/search-console
2. Click "Add property"
3. Enter your domain
4. Verify ownership
5. Submit sitemap

### 2. Google Analytics
1. Go to https://analytics.google.com
2. Create new property
3. Get tracking code
4. Add to HTML `<head>`:
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'GA_ID');
   </script>
   ```

### 3. Submit to Bing
1. Go to https://www.bing.com/webmasters
2. Add your site
3. Verify and submit sitemap

---

## 🎯 Post-Launch Checklist

- [ ] Domain is live and resolving
- [ ] SSL certificate showing (green lock)
- [ ] All pages load correctly
- [ ] Mobile responsive confirmed
- [ ] Contact form working
- [ ] Social links configured
- [ ] Google Search Console set up
- [ ] Analytics tracking enabled
- [ ] Sitemap submitted
- [ ] Backup of files created

---

## 📞 Getting Help

**Netlify Support:** https://netlify.com/support
**GitHub Docs:** https://docs.github.com
**Domain Registrar Support:** Contact your registrar

---

## 🔄 Continuous Updates

Your deployment is now complete! To keep your portfolio updated:

1. **Monthly:** Update portfolio examples
2. **Quarterly:** Add new testimonials
3. **As needed:** Update contact information

Simply commit and push changes to GitHub - Netlify handles the rest!

---

**Congratulations! Your professional portfolio is now live on the web! 🎉**

For questions, refer to README.md or QUICKSTART.md
