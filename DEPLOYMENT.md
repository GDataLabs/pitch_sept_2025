# Deployment Guide

## Quick GitHub Pages Setup

1. **Create GitHub Repository**
   ```bash
   # Navigate to the deployment folder
   cd github-deployment
   
   # Initialize git repository
   git init
   
   # Add all files
   git add .
   
   # Initial commit
   git commit -m "Initial G-Data Labs investor pitch presentation"
   
   # Add GitHub remote (replace with your repository URL)
   git remote add origin https://github.com/YOUR_USERNAME/gdata-investor-pitch.git
   
   # Push to GitHub
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click "Settings" tab
   - Scroll to "Pages" section
   - Under "Source", select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click "Save"

3. **Access Your Site**
   - Your presentation will be available at:
   - `https://YOUR_USERNAME.github.io/REPOSITORY_NAME`

## File Size Considerations

⚠️ **Important**: GitHub has file size limits:
- Individual files: 100MB maximum
- Repository total: 1GB recommended maximum

### Large Video Files
If any video files exceed 100MB, consider:

1. **Git LFS (Large File Storage)**
   ```bash
   # Install Git LFS
   git lfs install
   
   # Track large video files
   git lfs track "*.mp4"
   git lfs track "*.mov"
   git lfs track "*.MOV"
   
   # Add .gitattributes
   git add .gitattributes
   git commit -m "Add Git LFS tracking"
   ```

2. **External Hosting** (Alternative)
   - Host large videos on Vimeo, YouTube, or AWS S3
   - Update HTML to use external URLs
   - Reduces repository size significantly

3. **Video Compression**
   - Use tools like HandBrake or FFmpeg
   - Target 720p resolution for web
   - H.264 codec for compatibility

## Performance Optimization

### Before Deployment:
1. **Compress Images**
   - Use WebP format where possible
   - Optimize PNG/JPG files
   - Maximum width: 1920px for desktop

2. **Video Optimization**
   - Compress for web delivery
   - Add poster images for faster loading
   - Consider multiple quality options

3. **Code Minification**
   - Minify CSS if file becomes large
   - Remove unnecessary comments
   - Optimize JavaScript

## Custom Domain Setup (Optional)

1. **Purchase Domain**
   - Buy domain from registrar (Namecheap, GoDaddy, etc.)

2. **Configure DNS**
   - Add CNAME record pointing to: `YOUR_USERNAME.github.io`
   - Or use GitHub's IP addresses for A records

3. **Update GitHub Settings**
   - In repository settings > Pages
   - Add your custom domain
   - Enable "Enforce HTTPS"

## Monitoring & Analytics

### GitHub Pages Analytics
- GitHub provides basic traffic analytics
- View in repository Insights > Traffic

### Google Analytics (Optional)
```html
<!-- Add to <head> section -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## Security Considerations

1. **No Sensitive Data**
   - Never commit API keys or credentials
   - Remove any test data or private information

2. **Content Review**
   - Ensure all content is appropriate for public viewing
   - Verify video permissions and licensing

3. **Access Control**
   - Repository can be public or private
   - GitHub Pages works with both

## Troubleshooting

### Common Issues:

1. **Videos Not Playing**
   - Check file paths are correct
   - Ensure video formats are web-compatible
   - Verify MIME types

2. **Images Not Loading**
   - Confirm file paths match case-sensitive URLs
   - Check image formats (PNG, JPG, SVG supported)

3. **Site Not Updating**
   - Allow 5-10 minutes for GitHub Pages deployment
   - Check repository Actions tab for build status
   - Clear browser cache

4. **Mobile Responsiveness**
   - Test on various devices
   - Use Chrome DevTools device simulation
   - Adjust viewport meta tag if needed

## Backup Strategy

1. **Repository Backup**
   - Keep local copy of repository
   - Consider GitLab or Bitbucket mirrors

2. **Asset Backup**
   - Store original video files separately
   - Backup source design files
   - Document asset sources and licenses

## Updates and Maintenance

1. **Content Updates**
   ```bash
   # Make changes to files
   git add .
   git commit -m "Update presentation content"
   git push origin main
   ```

2. **Regular Maintenance**
   - Update CDN library versions annually
   - Test cross-browser compatibility
   - Monitor performance metrics
   - Update contact information as needed

---

**Need Help?** Contact Morgan Jones at morgan.jones@g-datalabs.com