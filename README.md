# Aditya Rao - Portfolio Website

A sleek, dark-themed portfolio website showcasing professional experience, skills, and contact information with a modern, unique design.

## 🌟 Features

- **Dark Theme**: Eye-friendly dark design with neon green accents
- **Animated Background**: Floating gradient orbs for visual interest
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Resume Download**: Prominent download button for easy resume access
- **Concise Content**: Highlights and key achievements rather than full details
- **Modern UI/UX**: Smooth animations, glowing effects, and hover interactions
- **Sections**:
  - Hero section with call-to-action
  - About with statistics cards
  - Experience highlights (outline format)
  - Combined Education & Certifications
  - Tech stack organized by category
  - Contact information with download option

## 🚀 Hosting Options (Free)

### 1. GitHub Pages (Recommended)

**Steps:**
1. Create a GitHub account at [github.com](https://github.com)
2. Create a new repository named `your-username.github.io`
3. Upload these files to the repository:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/your-username/your-username.github.io.git
   git push -u origin main
   ```
4. Go to repository Settings → Pages
5. Select branch `main` and folder `/ (root)`
6. Your site will be live at `https://your-username.github.io`

### 2. Netlify

**Steps:**
1. Go to [netlify.com](https://netlify.com)
2. Sign up/Login with GitHub
3. Click "Add new site" → "Deploy manually"
4. Drag and drop your portfolio folder
5. Your site will be live with a custom Netlify URL
6. Optional: Configure custom domain in site settings

### 3. Vercel

**Steps:**
1. Go to [vercel.com](https://vercel.com)
2. Sign up/Login with GitHub
3. Click "New Project"
4. Import your repository or drag and drop files
5. Deploy - your site will be live instantly

### 4. Cloudflare Pages

**Steps:**
1. Go to [pages.cloudflare.com](https://pages.cloudflare.com)
2. Sign up/Login
3. Create a project
4. Connect your GitHub repository or upload files
5. Deploy

## 📁 File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # Stylesheet
├── script.js           # JavaScript for interactivity
└── README.md          # This file
```

## 🎨 Customization

### Colors
Edit CSS variables in `styles.css` to change the theme:
```css
:root {
    --primary-color: #00ff88;      /* Neon Green */
    --secondary-color: #00d4ff;    /* Cyan */
    --accent-color: #ff0080;       /* Hot Pink */
    --bg-primary: #0a0a0a;         /* Dark Background */
}
```

### Switch to Light Theme
Change these variables for a light theme:
```css
--bg-primary: #ffffff;
--text-primary: #1a1a1a;
--bg-card: #f5f5f5;
```

### Content
Edit your information directly in `index.html`:
- Personal details in hero section
- Experience in timeline section
- Skills in skills grid
- etc.

### Adding Your Photo
1. Add your image file to the portfolio folder
2. In `index.html`, add an img tag in the hero or about section:
```html
<img src="your-photo.jpg" alt="Aditya Rao" class="profile-photo">
```
3. Style it in `styles.css`

## 🔧 Technologies Used

- HTML5
- CSS3 (with CSS Grid & Flexbox)
- Vanilla JavaScript
- Font Awesome Icons
- Google Fonts

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 🎯 Design Philosophy

- **Dark Mode First**: Designed for reduced eye strain and modern aesthetics
- **Minimalist Content**: Shows key highlights, full details available in resume download
- **Visual Hierarchy**: Clear section numbering and organized information flow
- **Unique Elements**: Animated gradient orbs, glowing effects, and smooth transitions

## 📈 Performance

- Optimized for fast loading
- No heavy frameworks or libraries
- Only external dependency: Font Awesome icons
- Smooth animations with CSS transforms and hardware acceleration
- Animated background using pure CSS

## 🤝 Contact

- **Email**: adityarao90909@gmail.com
- **Phone**: +91 7483254698
- **LinkedIn**: [linkedin.com/in/aditya-rao](https://www.linkedin.com/in/aditya-rao)
- **Location**: Bengaluru, India

## 📄 License

This portfolio is open source and available for personal use.

---

**Built with ❤️ by Aditya Rao**

