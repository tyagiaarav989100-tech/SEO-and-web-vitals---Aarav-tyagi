# DEPLOYMENT GUIDE

## 🚀 Complete Deployment Instructions

This guide covers deploying your programming portfolio to various platforms.

---

## 1. NETLIFY DEPLOYMENT (Recommended - Free)

### Option A: Connect via GitHub
1. Push your project to GitHub
2. Go to [netlify.com](https://netlify.com)
3. Click "New site from Git"
4. Select GitHub and authorize
5. Choose your repository
6. Set Build Settings:
   - Build command: (leave empty)
   - Publish directory: (leave empty or ./)
7. Click "Deploy site"

### Option B: Drag and Drop
1. Go to [netlify.com](https://netlify.com)
2. Drag your project folder onto the upload area
3. Site automatically deploys

### Option C: Netlify CLI
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login
netlify login

# Deploy
netlify deploy

# Deploy to production
netlify deploy --prod
```

### Configure Custom Domain on Netlify
1. Go to Site Settings → Domain Management
2. Click "Add custom domain"
3. Enter your domain
4. Update your domain's DNS settings with Netlify nameservers

---

## 2. VERCEL DEPLOYMENT (Recommended - Free)

### Prerequisites
- GitHub account with your project
- Free Vercel account

### Steps
1. Go to [vercel.com](https://vercel.com)
2. Click "Import Project"
3. Select "Import Git Repository"
4. Choose your GitHub repo
5. Project settings:
   - Framework: Other/Static
   - Build Command: (leave empty)
   - Output Directory: (leave empty)
6. Click "Deploy"

### Add Custom Domain
1. Go to project settings
2. Click "Domains"
3. Add your domain
4. Update DNS settings

---

## 3. GITHUB PAGES DEPLOYMENT (Free)

### Requirements
- GitHub account
- Repository named `yourusername.github.io` (for personal site)

### Steps
1. Create new repository named `yourusername.github.io`
2. Clone locally:
   ```bash
   git clone https://github.com/yourusername/yourusername.github.io.git
   ```

3. Add your files:
   ```bash
   cd yourusername.github.io
   # Copy all your portfolio files here
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

4. Site is live at `https://yourusername.github.io`

### For Project Repository
1. Create repository: `portfolio`
2. Add files and push to GitHub
3. Go to Settings → Pages
4. Set source to `main` branch
5. Site available at `https://yourusername.github.io/portfolio`

---

## 4. TRADITIONAL HOSTING (Shared Hosting)

### Upload via FTP
1. Use FTP client (FileZilla, Cyberduck, etc.)
2. Connect to your hosting:
   - Host: your.host.com
   - Username: provided by host
   - Password: provided by host
3. Navigate to `public_html` folder
4. Upload all files maintaining folder structure

### Via cPanel (if available)
1. Login to cPanel
2. Go to "File Manager"
3. Navigate to `public_html`
4. Upload files as ZIP and extract

### Important Files
- Place `index.html` in root directory
- Include `robots.txt` in root
- Include `.htaccess` if using Apache

---

## 5. AWS S3 + CLOUDFRONT

### S3 Setup
1. Create S3 bucket with name matching your domain
2. Upload all files to S3
3. Set bucket policy for public access:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::your-bucket-name/*"
       }
     ]
   }
   ```

4. Enable static website hosting

### CloudFront Setup
1. Create CloudFront distribution
2. Set S3 bucket as origin
3. Set default root object to `index.html`
4. Create SSL certificate via ACM
5. Add your domain as CNAME

---

## 6. HEROKU DEPLOYMENT

### For Static Sites
1. Create `Procfile`:
   ```
   web: python -m http.server $PORT
   ```

2. Create `runtime.txt`:
   ```
   python-3.9.5
   ```

3. Deploy:
   ```bash
   heroku login
   heroku create your-app-name
   git push heroku main
   ```

---

## PRE-DEPLOYMENT CHECKLIST

- [ ] Update all personal information
- [ ] Change color scheme if desired
- [ ] Add all project descriptions
- [ ] Update social media links
- [ ] Test all navigation links
- [ ] Test form functionality
- [ ] Check mobile responsiveness
- [ ] Update sitemap.xml with your domain
- [ ] Update robots.txt with your domain
- [ ] Add Google Analytics (optional)
- [ ] Set up custom domain
- [ ] Enable HTTPS/SSL

---

## DOMAIN SETUP

### Option 1: Netlify Managed
- Easiest option
- Free SSL certificate included
- Automatic renewal

### Option 2: External Domain
1. Buy domain from registrar (GoDaddy, Namecheap, etc.)
2. Point nameservers to:
   - Netlify: use Netlify nameservers
   - GitHub Pages: use GitHub nameservers
   - AWS: create Route 53 hosted zone
3. Update DNS records

### Option 3: CNAME Records
- Create CNAME record pointing to your hosting

---

## PERFORMANCE OPTIMIZATION

### Before Deployment
1. Minify CSS and JavaScript
2. Optimize images
3. Enable gzip compression
4. Set up caching headers
5. Use CDN for static assets

### Tools
- Google PageSpeed Insights
- GTmetrix
- WebPageTest
- Lighthouse

### Target Scores
- Performance: 90+
- Accessibility: 95+
- Best Practices: 95+
- SEO: 100

---

## SEO SETUP

### Google Search Console
1. Go to [search.google.com/search-console](https://search.google.com/search-console)
2. Add your property
3. Upload sitemap: `/sitemap.xml`
4. Submit robots.txt
5. Request indexing

### Google Analytics
1. Create GA account
2. Add tracking code to `<head>` of index.html
3. Monitor traffic and behavior

### Bing Webmaster Tools
1. Verify your site
2. Submit sitemap
3. Monitor search analytics

---

## SSL CERTIFICATE

### Free SSL Options
- Netlify: Automatic
- Vercel: Automatic
- GitHub Pages: Automatic
- Let's Encrypt: Free (for other hosts)

### Force HTTPS (in .htaccess)
```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

---

## MONITORING & MAINTENANCE

### Set Up Alerts
- 404 errors
- Server downtime
- SSL certificate expiration
- Performance degradation

### Regular Updates
- Update contact information
- Add new projects
- Update blog posts
- Monitor analytics
- Check for broken links

### Backup
- Regular backups to local storage
- Version control via Git
- Export analytics data

---

## TROUBLESHOOTING

### Site Not Loading
- Check if files are uploaded correctly
- Verify index.html is in root
- Check browser console for errors
- Clear cache and try again

### Links Not Working
- Ensure all file paths are correct
- Check that HTML files exist
- Verify relative vs absolute paths

### Styles Not Applied
- Clear browser cache
- Check CSS file path
- Verify MIME type headers
- Check for CSS syntax errors

### JavaScript Not Working
- Check console for errors
- Verify file paths
- Check for browser compatibility
- Test on different browsers

---

## COST BREAKDOWN

| Platform | Cost | SSL | Domain |
|----------|------|-----|--------|
| Netlify | Free | ✓ | Paid |
| Vercel | Free | ✓ | Paid |
| GitHub Pages | Free | ✓ | Paid |
| Shared Hosting | $5-15/mo | Paid | Free |
| AWS S3 | <$1/mo | Paid | Paid |

---

## NEXT STEPS

1. Choose a deployment platform
2. Follow the specific instructions
3. Set up custom domain
4. Configure analytics
5. Monitor performance
6. Maintain and update regularly

---

For more help, visit the official documentation for your chosen platform!
