# CUSTOMIZATION GUIDE

## Complete Customization Reference

### Table of Contents
1. [Text & Content](#text--content)
2. [Colors & Styling](#colors--styling)
3. [Images & Media](#images--media)
4. [Layout & Structure](#layout--structure)
5. [Functionality](#functionality)

---

## Text & Content

### Change Logo/Brand Name
**File:** `index.html` (and other pages)

**Find:**
```html
<div class="logo">DevPortfolio</div>
```

**Replace with:**
```html
<div class="logo">Your Name</div>
```

**Appears in:** Navigation bar on all pages

---

### Update Hero Section

**File:** `index.html`

**Find:**
```html
<h1>Hi, I'm a Full Stack Developer</h1>
<p>Building amazing web experiences with modern technologies</p>
```

**Replace with:**
```html
<h1>Hi, I'm [Your Name]</h1>
<p>[Your profession/tagline]</p>
```

**Examples:**
- Freelance Web Developer building digital solutions
- UI/UX Designer passionate about user experience
- Full Stack Engineer specializing in React and Node.js

---

### Personalize About Section

**File:** `index.html`

**Find:**
```html
<p>I'm a passionate developer with expertise in web technologies. I love creating responsive, user-friendly applications...</p>
```

**Replace with your bio:**
```html
<p>Your personal story and professional background here.</p>
<p>What drives you, your experience, and what you enjoy doing.</p>
```

**Tips:**
- Keep it 2-3 paragraphs
- Make it personal and genuine
- Mention your experience level
- Include what makes you unique

---

### Update Skills

**File:** `index.html` - Skills Section

**Find:**
```html
<div class="skill-card">
    <h3>Frontend</h3>
    <ul>
        <li>HTML5 & CSS3</li>
        <li>JavaScript (ES6+)</li>
        <li>React</li>
        <li>Responsive Design</li>
    </ul>
</div>
```

**Modify the skills list:**
```html
<div class="skill-card">
    <h3>Your Category</h3>
    <ul>
        <li>Your skill 1</li>
        <li>Your skill 2</li>
        <li>Your skill 3</li>
        <li>Your skill 4</li>
    </ul>
</div>
```

**Add More Categories:**
- Duplicate entire skill-card div
- Change h3 text and ul contents

---

### Add Your Projects

**File:** `index.html` - Featured Projects

**Find:**
```html
<div class="project-card">
    <div class="project-image" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);"></div>
    <h3>E-Commerce Platform</h3>
    <p>Full-stack e-commerce solution...</p>
    <div class="project-tech">
        <span class="tech-tag">React</span>
        <span class="tech-tag">Node.js</span>
        <span class="tech-tag">MongoDB</span>
    </div>
    <a href="#" class="project-link">View Project →</a>
</div>
```

**Replace with your project:**
```html
<div class="project-card">
    <div class="project-image" style="background: linear-gradient(135deg, #your-color1 0%, #your-color2 100%);"></div>
    <h3>Your Project Title</h3>
    <p>Your project description (1-2 sentences)</p>
    <div class="project-tech">
        <span class="tech-tag">Technology 1</span>
        <span class="tech-tag">Technology 2</span>
        <span class="tech-tag">Technology 3</span>
    </div>
    <a href="your-project-link" class="project-link">View Project →</a>
</div>
```

**Tips:**
- Keep descriptions brief
- List actual technologies used
- Link to live project or GitHub repo
- Use colors that match your brand

---

### Update Contact Information

**File:** `index.html` - Contact Section & Footer

**Social Links:**
```html
<div class="social-links">
    <a href="https://github.com/yourname" class="social-link">GitHub</a>
    <a href="https://linkedin.com/in/yourname" class="social-link">LinkedIn</a>
    <a href="https://twitter.com/yourname" class="social-link">Twitter</a>
    <a href="mailto:your@email.com" class="social-link">Email</a>
</div>
```

---

## Colors & Styling

### Change Primary Colors

**File:** `styles.css` - Root Variables

**Find:**
```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --accent-color: #f093fb;
    --text-dark: #2d3748;
    --text-light: #718096;
    --bg-light: #f7fafc;
    --border-color: #e2e8f0;
}
```

**Customize:**
```css
:root {
    --primary-color: #your-main-color;
    --secondary-color: #your-secondary;
    --accent-color: #your-accent;
    /* ... rest of colors ... */
}
```

### Color Picker Tools
- [ColorPicker.com](https://colordot.it/)
- [Coolors.co](https://coolors.co/)
- [Adobe Color](https://color.adobe.com/)

### Color Scheme Ideas

**Professional Blue:**
- Primary: #0066cc
- Secondary: #003d99
- Accent: #0099ff

**Modern Purple:**
- Primary: #667eea
- Secondary: #764ba2
- Accent: #f093fb

**Fresh Green:**
- Primary: #10b981
- Secondary: #059669
- Accent: #34d399

**Bold Red:**
- Primary: #dc2626
- Secondary: #991b1b
- Accent: #f87171

---

### Change Button Colors

**File:** `styles.css`

**Find:**
```css
.cta-button {
    background-color: white;
    color: var(--primary-color);
}
```

**Modify:**
```css
.cta-button {
    background-color: var(--primary-color);
    color: white;
}
```

---

### Modify Font

**File:** `styles.css`

**Find:**
```css
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
```

**Change to:**
```css
font-family: 'Your Font Name', sans-serif;
```

**Add to HTML `<head>`:**
```html
<link href="https://fonts.googleapis.com/css2?family=Your+Font+Name&display=swap" rel="stylesheet">
```

**Google Font Examples:**
- Poppins (Modern)
- Inter (Clean)
- Playfair Display (Elegant)
- Space Mono (Technical)
- Roboto (Professional)

---

### Change Spacing/Padding

**File:** `styles.css`

Find sections and modify `padding` values:
```css
.section {
    padding: 100px 0; /* Change 100px to your value */
}
```

---

### Modify Hero Section Height

**File:** `styles.css`

**Find:**
```css
.hero {
    min-height: 100vh;
    padding: 150px 0;
}
```

**Change:**
```css
.hero {
    min-height: 100vh;  /* Change to 80vh, 90vh, etc. */
    padding: 150px 0;   /* Adjust padding as needed */
}
```

---

## Images & Media

### Add Hero Background Image

**File:** `styles.css` - .hero class

**Add:**
```css
.hero {
    background-image: url('your-image.jpg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    /* Keep gradient for overlay */
    background: linear-gradient(135deg, rgba(102, 126, 234, 0.8) 0%, rgba(118, 75, 162, 0.8) 100%), 
                url('your-image.jpg') center/cover fixed;
}
```

### Add Project Images

**File:** `index.html` or `projects.html`

**Replace gradient with image:**
```html
<!-- Old: Gradient -->
<div class="project-image" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);"></div>

<!-- New: Image -->
<div class="project-image" style="background-image: url('project-screenshot.jpg'); background-size: cover; background-position: center;"></div>
```

### Optimize Images
- Compress images before uploading
- Use PNG for graphics, JPG for photos
- Aim for <100KB per image
- Tools: TinyPNG, ImageOptim, Squoosh

---

### Add Profile Photo

**File:** `index.html` - About Section

**Add:**
```html
<div class="about-content">
    <img src="your-photo.jpg" alt="Your Name" style="
        width: 200px;
        height: 200px;
        border-radius: 50%;
        object-fit: cover;
        margin-bottom: 2rem;
        border: 4px solid var(--primary-color);
    ">
    <div class="about-text">
        <!-- Your bio here -->
    </div>
</div>
```

---

## Layout & Structure

### Add New Section

**Basic Structure:**
```html
<section id="section-name" class="section-name">
    <div class="container">
        <h2>Section Title</h2>
        <p>Content here</p>
    </div>
</section>
```

**Add Styling:**
```css
.section-name {
    padding: 100px 0;
    background-color: var(--bg-light);
}

.section-name h2 {
    font-size: 2.5rem;
    margin-bottom: 2rem;
    text-align: center;
}
```

---

### Modify Grid Columns

**File:** `styles.css`

**Find grids:**
```css
.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
    gap: 2rem;
}
```

**Modify:**
```css
/* 2 columns */
grid-template-columns: repeat(2, 1fr);

/* 4 columns */
grid-template-columns: repeat(4, 1fr);

/* Single column */
grid-template-columns: 1fr;
```

---

### Change Card Height/Width

**File:** `styles.css`

**Modify project-card:**
```css
.project-card {
    min-height: 400px; /* Change height */
    width: 100%;
}
```

---

## Functionality

### Add Contact Form Handling

**File:** `script.js`

**Replace the simulated submission with real backend:**
```javascript
fetch('https://your-backend.com/api/contact', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name, email, message })
})
.then(response => response.json())
.then(data => {
    showNotification('Message sent successfully!', 'success');
    contactForm.reset();
})
.catch(error => {
    showNotification('Error sending message', 'error');
});
```

### Form Services (No Backend Needed)
- [Formspree](https://formspree.io/) - Free form endpoint
- [Basin](https://usebasin.com/) - Simple form submission
- [EmailJS](https://www.emailjs.com/) - Direct email from browser

---

### Add Google Analytics

**File:** `index.html` - In `<head>`

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'GA_ID');
</script>
```

Replace `GA_ID` with your tracking ID from Google Analytics.

---

### Add Dark Mode Toggle

**File:** `script.js` - Add function:

```javascript
function toggleDarkMode() {
    document.body.classList.toggle('dark-mode');
    localStorage.setItem('darkMode', document.body.classList.contains('dark-mode'));
}

// Check saved preference
if (localStorage.getItem('darkMode') === 'true') {
    document.body.classList.add('dark-mode');
}
```

**File:** `styles.css` - Add:

```css
body.dark-mode {
    background-color: #1a202c;
    color: #e2e8f0;
}

body.dark-mode .project-card {
    background-color: #2d3748;
}
```

---

### Modify Navigation Menu

**File:** `index.html`

**Find:**
```html
<ul class="nav-links">
    <li><a href="#home" class="nav-link">Home</a></li>
    <li><a href="#about" class="nav-link">About</a></li>
    <!-- ... more links ... -->
</ul>
```

**Add/Remove Links:**
```html
<ul class="nav-links">
    <li><a href="#home" class="nav-link">Home</a></li>
    <li><a href="blog.html" class="nav-link">Blog</a></li>
    <li><a href="#services" class="nav-link">Services</a></li>
    <li><a href="#contact" class="nav-link">Contact</a></li>
</ul>
```

---

### Change Animation Speed

**File:** `styles.css`

**Find transitions:**
```css
transition: all 0.3s ease; /* Change 0.3s */
```

**Options:**
- `0.2s` - Very fast
- `0.3s` - Default (recommended)
- `0.5s` - Slow
- `1s` - Very slow

---

## Advanced Customizations

### Add Font Icons

**Include Font Awesome in `<head>`:**
```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
```

**Use in HTML:**
```html
<i class="fas fa-github"></i> GitHub
<i class="fas fa-linkedin"></i> LinkedIn
```

---

### Add Smooth Scroll Behavior

**File:** `styles.css` - Already included:
```css
html {
    scroll-behavior: smooth;
}
```

---

### Add Mobile Menu Animation

**Already implemented in `styles.css` and `script.js`**

No changes needed, but you can modify menu appearance by editing `.hamburger` and `.nav-links` classes.

---

## Testing Your Changes

1. **Save Changes** - Always save files after editing
2. **Refresh Browser** - Press F5 or Ctrl+Shift+R (hard refresh)
3. **Check Console** - Press F12 to open DevTools
4. **Test Responsive** - Resize browser window or use mobile view
5. **Validate HTML** - Use [W3C Validator](https://validator.w3.org/)

---

## Backup Your Changes

1. Keep original files as backup
2. Use Git for version control
3. Save changes to multiple locations
4. Document what you changed

---

## Quick Reference

| Element | File | Class/ID |
|---------|------|----------|
| Logo | index.html | .logo |
| Navigation | index.html | .navbar |
| Hero | index.html | .hero |
| About | index.html | .about |
| Skills | index.html | .skills |
| Projects | index.html | .projects |
| Contact | index.html | .contact |
| Footer | index.html | .footer |
| Colors | styles.css | :root |
| Typography | styles.css | body |

---

**Remember:** Most customizations are in `index.html` for content and `styles.css` for styling. Start there!

For more help, check README.md or QUICK_START.md.
