# QUICK START GUIDE

## 5-Minute Setup

### Step 1: View Your Site (30 seconds)
```bash
# Option A: Double-click index.html
# Your site opens in default browser

# Option B: Use Python (if installed)
cd "your-portfolio-folder"
python -m http.server 8000
# Then visit: http://localhost:8000
```

### Step 2: Customize Your Information (2-3 minutes)

Open `index.html` and find these sections:

#### Update Hero Section
```html
<h1>Hi, I'm a Full Stack Developer</h1>
<p>Building amazing web experiences with modern technologies</p>
```
**Change to:**
```html
<h1>Hi, I'm [YOUR NAME]</h1>
<p>[YOUR TAGLINE/PROFESSION]</p>
```

#### Update Logo
```html
<div class="logo">DevPortfolio</div>
```
**Change to:**
```html
<div class="logo">Your Name</div>
```

#### Update About Section
Find and replace the about text with your bio:
```html
<p>I'm a passionate developer with expertise in web technologies...</p>
```

#### Update Projects
Replace project titles and descriptions:
```html
<h3>E-Commerce Platform</h3>
<p>Full-stack e-commerce solution with product catalog...</p>
```

#### Update Contact Form
The form already has validation. To make it functional, see DEPLOYMENT_GUIDE.md

### Step 3: Colors (1 minute)

Open `styles.css` and edit these variables:
```css
:root {
    --primary-color: #667eea;      /* Main color */
    --secondary-color: #764ba2;    /* Secondary color */
    --accent-color: #f093fb;       /* Accent color */
    --text-dark: #2d3748;          /* Text color */
}
```

### Step 4: Deploy (2-3 minutes)

Choose one (easiest first):

#### Option A: Netlify (Easiest)
1. Drag your portfolio folder to [netlify.com](https://netlify.com)
2. Your site is live instantly!

#### Option B: GitHub Pages
1. Create GitHub repo named `yourusername.github.io`
2. Upload files via GitHub web interface
3. Your site is live at `https://yourusername.github.io`

#### Option C: Any Web Host
1. Use FTP to upload files
2. Point domain to host
3. Your site is live!

---

## File Guide

| File | Purpose | Edit? |
|------|---------|-------|
| index.html | Main page | ✓ Yes - add your info |
| styles.css | All colors and layout | ✓ Yes - customize colors |
| script.js | Animations and features | ⚠️ Only if advanced |
| projects.html | Projects gallery | ✓ Yes - add projects |
| blog.html | Blog posts | ✓ Yes - add articles |
| project-details.html | Project case study | ✓ Yes - add details |
| README.md | Documentation | ℹ️ Reference |
| DEPLOYMENT_GUIDE.md | Deploy instructions | ℹ️ Reference |
| robots.txt | SEO settings | ⚠️ Update domain |
| sitemap.xml | SEO settings | ⚠️ Update domain |

---

## Common Customizations

### 1. Change Font
In `styles.css`, find:
```css
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
```

Change to any Google Font:
```css
font-family: 'Poppins', sans-serif;
```

Then add to HTML `<head>`:
```html
<link href="https://fonts.googleapis.com/css2?family=Poppins&display=swap" rel="stylesheet">
```

### 2. Add Your Photo
```html
<div class="about-text">
    <img src="your-photo.jpg" alt="Your Name" style="width: 200px; border-radius: 10px;">
    <p>Your bio here...</p>
</div>
```

### 3. Add Social Links
Find footer section and update:
```html
<a href="https://github.com/yourname" class="social-link">GitHub</a>
<a href="https://linkedin.com/in/yourname" class="social-link">LinkedIn</a>
```

### 4. Change Hero Gradient
In `styles.css`, find `.hero`:
```css
background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
```

Try [colorgradient.io](https://colorgradient.io) to generate gradients!

### 5. Modify Animation Speed
In `styles.css`, find animations and change duration:
```css
@keyframes slideUp {
    /* Change 1s to 2s for slower animation */
}
transition: all 0.3s ease; /* Change 0.3s value */
```

---

## Testing Checklist

- [ ] Site loads in browser
- [ ] All links work
- [ ] Mobile version looks good (resize browser)
- [ ] Contact form shows success message
- [ ] Hamburger menu works on mobile
- [ ] Smooth scrolling works
- [ ] No console errors (F12 → Console)

---

## Next Steps

1. **Personalize** - Update all your information
2. **Add Projects** - Include your real projects
3. **Write Content** - Add your blog posts
4. **Choose Colors** - Make it match your style
5. **Test** - Check everything works
6. **Deploy** - Get it live on the internet
7. **Share** - Tell people about your portfolio!

---

## Stuck?

### Check These First
1. Did you update content in `index.html`?
2. Did you view in browser (not just file system)?
3. Did you hard-refresh (Ctrl+Shift+R)?
4. Check browser console (F12) for errors?

### Common Issues

**"Site looks broken"**
→ Check if all files are in same folder

**"Styles don't load"**
→ Make sure `styles.css` is in same folder as `index.html`

**"Links don't work"**
→ Check file names match exactly (case-sensitive on servers)

**"Colors look wrong"**
→ Clear browser cache (Ctrl+Shift+Delete)

---

## Tips for Success

✨ **Keep it Simple** - Your content matters more than fancy features

✨ **Use Real Projects** - Show actual work you're proud of

✨ **Keep Content Current** - Update projects and blog regularly

✨ **Mobile First** - Always test on your phone

✨ **Easy Navigation** - Make it obvious how to contact you

✨ **Fast Loading** - Compress images before uploading

✨ **Professional Look** - Use consistent fonts and spacing

---

## Resources

- [HTML Reference](https://www.w3schools.com/html/)
- [CSS Reference](https://www.w3schools.com/css/)
- [JavaScript Reference](https://www.w3schools.com/js/)
- [Color Picker](https://colordot.it/)
- [Gradient Generator](https://colorgradient.io/)
- [Icon Library](https://unicode-table.com/)

---

## You're Ready! 🎉

Your portfolio is now ready to customize. 

**Remember:** The best portfolio is one that's complete and live, not perfect and stuck on your computer!

**Next Step:** Start customizing right now! Open `index.html` and edit your content.

---

**Questions? Check README.md or DEPLOYMENT_GUIDE.md for more detailed help.**
