# Jiachen Sun - Personal Academic Website

A clean, professional academic website inspired by modern academic portfolios. Built with vanilla HTML, CSS, and JavaScript for GitHub Pages deployment.

## 🚀 Live Demo

Your website will be available at: `https://yourusername.github.io/` (replace with your GitHub username)

## 📁 Project Structure

```
personal-website/
├── index.html          # Main HTML file
├── style.css           # CSS styles
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🛠️ Setup Instructions

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com) and create a new repository
2. **Important**: Name it exactly `yourusername.github.io` (replace `yourusername` with your actual GitHub username)
3. Make sure it's set to **Public**
4. Initialize with a README (optional)

### Step 2: Upload Your Website Files

#### Option A: Using GitHub Web Interface
1. Go to your repository on GitHub
2. Click "uploading an existing file" or drag and drop files
3. Upload `index.html`, `style.css`, and `script.js`
4. Commit the changes

#### Option B: Using Git Commands
```bash
# Clone your repository
git clone https://github.com/yourusername/yourusername.github.io.git

# Copy the website files to the repository
cp index.html style.css script.js yourusername.github.io/

# Navigate to the repository
cd yourusername.github.io

# Add, commit, and push
git add .
git commit -m "Add personal academic website"
git push origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on **Settings** tab
3. Scroll down to **Pages** section
4. Under **Source**, select **Deploy from a branch**
5. Choose **main** branch and **/ (root)** folder
6. Click **Save**

### Step 4: Access Your Website

After a few minutes, your website will be live at:
`https://yourusername.github.io/`

## ✏️ Customization Guide

### Personal Information
Update the following in `index.html`:

1. **Name and Title**: Update the `<h1>` tag with your name
2. **Bio**: Modify the introduction paragraphs
3. **Google Scholar Link**: Update the href in navigation
4. **LinkedIn Link**: Update the href in navigation

### Research Areas
In the Research section, update:
- Research interests and focus areas
- Specific technologies and methodologies

### Publications
Replace the sample publications with your actual work:
1. Update publication titles
2. Add your co-authors
3. Update venue information
4. Add actual PDF/Code links from your repositories

### What's New Section
Keep this updated with:
- Recent paper acceptances
- Conference presentations
- New projects or collaborations
- Awards and recognitions

### Adding Your Photo
1. Add your profile photo to the repository (e.g., `profile.jpg`)
2. Replace the profile placeholder in HTML:
```html
<div class="profile-image">
    <img src="profile.jpg" alt="Jiachen Sun" />
</div>
```

## 🎨 Style Customization

### Colors
Main colors can be changed in `style.css`:
- Primary blue: `#007acc`
- Text: `#333`
- Background: `#fff`
- Light gray: `#fafafa`

### Fonts
Current font: Open Sans
To change, update the Google Fonts import in HTML and CSS font-family.

### Layout
The website is fully responsive and uses CSS Grid/Flexbox for layout.

## 🔧 Features

- **Responsive Design**: Works on all devices
- **Clean Academic Style**: Inspired by leading academic websites
- **Smooth Scrolling**: Enhanced navigation experience
- **Mobile Navigation**: Hamburger menu for mobile devices
- **Fade Animations**: Subtle animations for better UX
- **SEO Optimized**: Proper meta tags and semantic HTML
- **Fast Loading**: Minimal dependencies, optimized performance

## 📱 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## 🤝 Updates and Maintenance

### Regular Updates
- Add new publications as they're published
- Update the "What's New" section monthly
- Keep research interests current
- Update your bio as your career progresses

### Performance Tips
- Optimize images before uploading
- Keep file sizes minimal
- Test on different devices

## 📄 License

This template is free to use and modify for personal academic websites.

## 🆘 Support

If you encounter issues:
1. Check that file names match exactly
2. Ensure the repository name is `yourusername.github.io`
3. Wait a few minutes for GitHub Pages to update
4. Check the repository Settings > Pages for any error messages

---

**Note**: Replace all placeholder content with your actual information before deploying!
