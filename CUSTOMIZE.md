# Customization Checklist

Before deploying your portfolio live, customize all these elements:

## 👤 Personal Information

### Email Address
**File:** `index.html`
**Find all instances of:**
```
your.email@example.com
```
**Replace with:**
```
your-actual-email@gmail.com
```

**Locations:**
- Navigation CTA button
- Contact section email link
- Contact section "Email Me At"
- Contact form `action` attribute
- Footer contact link

---

### Phone Number (WhatsApp)
**File:** `index.html`
**Find:**
```
https://wa.me/1234567890
+1 (234) 567-890
```
**Replace with:**
```
https://wa.me/[YOUR-COUNTRY-CODE][YOUR-PHONE-WITHOUT-PLUS]
[YOUR-ACTUAL-PHONE]
```

**Example:**
```
https://wa.me/923001234567
+92 300 1234567
```

**Locations:**
- Contact section WhatsApp link
- Contact section phone display
- Footer connect section

---

### Your Name
**File:** `index.html`
**Find all instances of:**
```
Muhammad Kamran
M. Kamran
```
**Replace with:**
```
Your Full Name
Your Initials or Short Name
```

**Locations:**
- Logo/Header
- Hero section title
- Page title
- Meta description
- Footer copyright

Update in `index.html`:
```html
<title>Your Name | Ecommerce Virtual Assistant</title>
```

---

## 🛠️ Content Customization

### 1. About Section
**File:** `index.html`
**Section ID:** `about`

Update:
- Your background story
- Years of experience
- Key achievements
- Skills and expertise
- Client satisfaction percentage

### 2. Services Section
**File:** `index.html`
**Section ID:** `services`

For each service card:
- Service title
- Service description
- Icon (from FontAwesome)

**Current services:**
- Product Listing
- SEO Optimization
- Store Management
- Customer Support
- Inventory Management
- Product Research

**Customize:** Add your specific services or modify descriptions

---

### 3. "Why Choose Me" Section
**File:** `index.html`

Update the 4 key highlights:
- Replace "Reliable Communication" with your strength
- Replace "Fast Turnaround Time" with your strength
- Replace "Detail-Oriented Work" with your strength
- Replace "Long-Term Mindset" with your strength

Each should have:
- Icon
- Title
- Description

---

### 4. Work Process Section
**File:** `index.html`
**Section ID:** `work-process`

Update the 5 steps:
1. Understanding Needs ➜ Customize description
2. Research & Plan ➜ Customize description
3. Execution ➜ Customize description
4. Review & Optimize ➜ Customize description
5. Improvement ➜ Customize description

---

### 5. Portfolio Section
**File:** `index.html`
**Section ID:** `portfolio`

Update 4 portfolio items:

**Item 1: eBay Work**
- Title: Keep or change
- Description: Update with your eBay achievements
- Icon: Keep or change

**Item 2: Etsy Work**
- Title: Keep or change
- Description: Update with your Etsy achievements
- Icon: Keep or change

**Item 3: Walmart Work**
- Title: Keep or change
- Description: Update with your Walmart achievements
- Icon: Keep or change

**Item 4: Temu Work**
- Title: Keep or change
- Description: Update with your Temu achievements
- Icon: Keep or change

---

### 6. Testimonials Section
**File:** `index.html`
**Section ID:** `testimonials`

Update 3 client reviews:

**Template for each:**
```html
<p class="text-gray-700 italic mb-6">"Your testimonial text here"</p>
<div class="flex items-center gap-3">
  <div class="w-10 h-10 bg-[color] rounded-full flex items-center justify-center font-bold">[INITIAL]</div>
  <div>
    <h5 class="font-bold text-sm text-gray-800">[Client Name]</h5>
    <span class="text-xs text-gray-500">[Client Title/Marketplace]</span>
  </div>
</div>
```

---

## 🎨 Visual Customization

### 1. Brand Colors
**File:** `styles.css`
**Section:** `:root {}`

```css
:root {
  --brand-dark: #0f172a;    /* Main dark color - CHANGE THIS */
  --brand-blue: #2563eb;    /* Primary blue - CHANGE THIS */
  --brand-green: #10b981;   /* Accent green - CHANGE THIS */
  --brand-light: #f8fafc;   /* Light background - KEEP AS IS */
}
```

**How to find good colors:**
- Use https://colorhexa.com
- Use https://coolors.co
- Pick colors that match your brand

---

### 2. Add Your Photo
**File:** `index.html`
**Section:** About section (around line 280)

**Current:**
```html
<div class="absolute inset-0 flex items-center justify-center text-brand-blue">
  <i class="fa-solid fa-user-tie text-9xl opacity-50"></i>
</div>
```

**Replace with:**
```html
<img src="profile.jpg" alt="Your Name" class="w-full h-full object-cover relative z-10" />
```

**Instructions:**
1. Save your professional photo as `profile.jpg` in website folder
2. Image should be:
   - Square format recommended
   - High resolution (at least 400x400px)
   - Professional headshot
   - Well-lit

---

### 3. Change Fonts (Optional)
**File:** `index.html` and `styles.css`

Current: Poppins font

To change:
1. Go to https://fonts.google.com
2. Select a font (e.g., Inter, Roboto, Open Sans)
3. Copy the import link
4. Replace in `index.html` `<head>`:
   ```html
   <link href="https://fonts.googleapis.com/css2?family=YOUR-FONT:wght@400;600;700&display=swap" rel="stylesheet">
   ```

---

### 4. Update Meta Tags
**File:** `index.html`
**Section:** `<head>`

```html
<title>Your Name | Professional Service Title</title>
<meta name="description" content="Brief description about your services - max 160 characters">
<meta name="keywords" content="keyword1, keyword2, keyword3, keyword4">
```

---

## 📱 Social Links

**File:** `index.html`
**Section:** Footer

Update these in footer (around line 1200):

```html
<!-- WhatsApp -->
<a href="https://wa.me/YOUR-NUMBER">...</a>

<!-- Email -->
<a href="mailto:your-email@example.com">...</a>

<!-- LinkedIn (optional - add if you have)-->
<a href="https://linkedin.com/in/YOUR-PROFILE">...</a>

<!-- Fiverr (optional - add if you have)-->
<a href="https://fiverr.com/YOUR-PROFILE">...</a>
```

---

## 🔧 Form Customization

### Current State
The form currently uses `mailto:` which opens the default email client.

### For Production (Recommended)
Use **FormSpree.io** - Free email form service

1. Go to https://formspree.io
2. Create account
3. Create new form
4. Get your form ID
5. In `index.html`, find the form:
   ```html
   <form id="contactForm" onsubmit="handleContactForm(event)">
   ```
6. Change to:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
7. Remove onsubmit handler

---

## 📊 Analytics Setup (Optional)

Add Google Analytics after deployment:

1. Go to https://analytics.google.com
2. Create property for your domain
3. Get tracking ID (format: G-XXXXXXXXXX)
4. Add to `index.html` in `<head>`:
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'G-XXXXXXXXXX');
   </script>
   ```

---

## 📝 SEO Meta Data

**File:** `index.html`

Update in `<head>`:

```html
<!-- Title (max 60 characters) -->
<title>Your Name | Ecommerce Virtual Assistant</title>

<!-- Description (max 160 characters) -->
<meta name="description" content="Your professional description">

<!-- Keywords -->
<meta name="keywords" content="keyword1, keyword2, keyword3">

<!-- Author -->
<meta name="author" content="Your Name">
```

---

## ✅ Final Verification Checklist

### Content
- [ ] All placeholder text replaced
- [ ] Email address updated
- [ ] Phone number updated
- [ ] Name updated throughout
- [ ] Services customized
- [ ] Portfolio updated
- [ ] Testimonials added
- [ ] All links verified

### Visuals
- [ ] Brand colors updated
- [ ] Professional photo added
- [ ] Logo/branding adjusted
- [ ] All icons appropriate
- [ ] Images optimized

### Technical
- [ ] No console errors (F12 → Console)
- [ ] All links working
- [ ] Form submitting correctly
- [ ] Mobile responsive (test on phone)
- [ ] Fast loading (< 3 seconds)

### Metadata
- [ ] Page title updated
- [ ] Meta description updated
- [ ] Keywords optimized
- [ ] Social links correct

### Ready for Upload
- [ ] All files accounted for
- [ ] No unnecessary files
- [ ] .gitignore configured
- [ ] README.md complete
- [ ] All customizations done

---

## 📝 Quick Edit Summary Template

**Replace These:**
1. `your.email@example.com` → your-real-email
2. `1234567890` → your WhatsApp number
3. `Muhammad Kamran` → your name
4. `+1 (234) 567-890` → your phone
5. Section descriptions → your details
6. Portfolio items → your work
7. Testimonials → real reviews
8. Colors (#2563eb, #10b981) → your brand colors
9. Profile photo → your image
10. All placeholder text → your actual content

---

## 🚀 You're Ready!

Once all customizations are complete:
1. Test locally in browser
2. Check mobile responsiveness
3. Upload to GitHub
4. Deploy to Netlify
5. Add custom domain
6. Share with world! 🎉

For detailed deployment instructions, see **DEPLOY.md**

Questions? Check **README.md** or **QUICKSTART.md**
