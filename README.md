# Kandara TVC Website - Modern Revamp

A modern, responsive website for Kandara Technical and Vocational College built with HTML, CSS, and vanilla JavaScript.

![Kandara TVC](https://img.shields.io/badge/Built%20With-HTML%2FCSS%2FJS-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## 🎯 Overview

This is a complete revamp of the Kandara Technical and Vocational College website, featuring:

- **Modern Design:** Clean, professional UI with smooth animations
- **Fully Responsive:** Works perfectly on desktop, tablet, and mobile devices
- **Fast Performance:** Optimized for speed with vanilla JavaScript (no frameworks)
- **SEO Friendly:** Proper meta tags and semantic HTML
- **Accessibility:** WCAG compliant with keyboard navigation support

## 📁 Project Structure

```
REVAMP-SCHOOL-SITE/
├── index.html              # Homepage
├── about.html              # About page
├── programs.html           # Academic programs
├── admissions.html         # Admissions information
├── contact.html            # Contact page
├── management.html         # Leadership & management
├── css/
│   ├── style.css          # Main stylesheet
│   └── pages.css          # Page-specific styles
├── js/
│   └── main.js            # JavaScript functionality
├── assets/
│   └── README.md          # Assets folder guide
└── README.md              # This file
```

## ✨ Features

### Homepage
- **Hero Section:** Eye-catching hero with call-to-action buttons
- **Stats Counter:** Animated statistics showcase
- **Departments:** Overview of all academic departments
- **News & Events:** Latest college updates
- **Services:** Student affairs and support services

### Programs Page
- **Department Listings:** Comprehensive program information
- **Program Details:** Duration, certification levels, and highlights
- **Filter by Department:** Easy navigation through programs

### Admissions Page
- **Application Process:** Step-by-step guide
- **Entry Requirements:** Clear eligibility criteria
- **Required Documents:** Complete checklist
- **Fees Information:** Transparent fee structure
- **Industrial Attachment:** Information about practical training

### Contact Page
- **Contact Form:** Functional inquiry form with validation
- **Contact Information:** Phone, email, and location details
- **Google Maps:** Interactive map (placeholder included)
- **FAQ Section:** Common questions and answers

### About Page
- **College History:** Background and evolution
- **Mission & Vision:** Institutional goals
- **Core Values:** Guiding principles
- **Quick Facts:** Key information sidebar

### Management Page
- **Board of Governance:** Leadership structure
- **Executive Management:** Administrative team
- **Departments:** Key administrative offices

## 🚀 Getting Started

### Prerequisites

No installation required! This is a static website that runs directly in your browser.

### Quick Start

1. **Download/Clone the project:**
   ```bash
   git clone <repository-url>
   cd REVAMP-SCHOOL-SITE
   ```

2. **Open in browser:**
   - Simply double-click `index.html`
   - Or right-click and select "Open with" your browser

3. **Local Development Server (Optional):**
   
   Using Python:
   ```bash
   # Python 3
   python -m http.server 8000
   ```
   
   Using Node.js:
   ```bash
   npx serve
   ```
   
   Then open `http://localhost:8000` in your browser

## 🎨 Customization

### Colors

Edit CSS variables in `css/style.css`:

```css
:root {
    --primary-color: #1e40af;      /* Main brand color */
    --secondary-color: #f59e0b;    /* Accent color */
    --accent-color: #8b5cf6;       /* Purple accent */
    --text-dark: #1f2937;          /* Main text */
    --text-light: #6b7280;         /* Secondary text */
}
```

### Images

1. Add your images to the `assets/` folder
2. Update image references in HTML files
3. See `assets/README.md` for image guidelines

### Content

- **Navigation:** Update menu items in the `<nav>` section of each page
- **Contact Info:** Search for contact information and update phone/email
- **Social Media:** Update social media links in the footer
- **Application Form:** Replace Google Forms link with your actual form

### Logo

Replace the logo by adding your file:
```html
<img src="assets/logo.png" alt="Kandara TVC Logo">
```

## 🔧 Technical Details

### Technologies Used

- **HTML5:** Semantic markup
- **CSS3:** Modern styling with Flexbox & Grid
- **JavaScript (ES6):** Vanilla JS for interactivity
- **Font Awesome 6.4:** Icon library (via CDN)
- **Google Fonts:** Typography (via system fonts)

### Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

### Key Features Implemented

1. **Responsive Navigation**
   - Desktop: Dropdown menus
   - Mobile: Hamburger menu with smooth transitions

2. **Scroll Effects**
   - Sticky navigation with scroll detection
   - Scroll-to-top button
   - Smooth scroll for anchor links

3. **Animations**
   - Fade-in effects on scroll
   - Counter animations for statistics
   - Hover transitions on cards

4. **Form Validation**
   - Client-side validation
   - Email and phone number validation
   - Success/error messages

5. **Performance Optimizations**
   - Lazy loading for images
   - Intersection Observer API
   - Optimized CSS and JavaScript
   - No external frameworks (faster load times)

## 📱 Responsive Design

The website is fully responsive with breakpoints at:

- **Desktop:** 1200px and above
- **Tablet:** 768px - 1199px
- **Mobile:** Below 768px

Test responsive design:
- Chrome DevTools (F12 → Toggle Device Toolbar)
- Firefox Responsive Design Mode
- Physical devices

## 🔒 Security & Best Practices

- ✅ No inline JavaScript (CSP friendly)
- ✅ Input validation on forms
- ✅ Secure external links (`rel="noopener"`)
- ✅ HTTPS ready
- ✅ No jQuery or heavy libraries

## 🌐 Deployment Options

### Option 1: GitHub Pages (Free)

1. Create a GitHub repository
2. Upload all files
3. Go to Settings → Pages
4. Select main branch
5. Your site will be live at `https://username.github.io/repo-name`

### Option 2: Netlify (Free)

1. Create account at [netlify.com](https://netlify.com)
2. Drag and drop your folder
3. Site is live instantly with custom domain support

### Option 3: Vercel (Free)

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in project folder
3. Follow prompts

### Option 4: Traditional Hosting

Upload all files via FTP to your hosting provider's `public_html` or `www` folder.

## 📝 Customization Checklist

- [ ] Replace logo in `assets/`
- [ ] Update contact information (phone, email, address)
- [ ] Add real campus images
- [ ] Update social media links
- [ ] Customize color scheme
- [ ] Update Google Maps embed with actual location
- [ ] Replace application form link
- [ ] Add actual staff photos to management page
- [ ] Update program details and fees
- [ ] Add academic calendar dates
- [ ] Configure Google Analytics (if needed)

## 🐛 Troubleshooting

**Images not showing?**
- Check file paths are correct
- Ensure images are in the `assets/` folder
- Check image file extensions match HTML references

**Menu not working on mobile?**
- Clear browser cache
- Check JavaScript is enabled
- Verify `main.js` is loading correctly

**Forms not submitting?**
- Update form action URL
- Check form validation
- Test with different email addresses

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

For support and questions:

- **Email:** info@kandaratech.ac.ke
- **Website:** https://kandaratech.ac.ke
- **Location:** Kandara, Murang'a County, Kenya

## 🎓 About Kandara TVC

Kandara Technical and Vocational College is a public TVET institution dedicated to empowering the next generation of skilled professionals through quality technical and vocational education.

---

**Built with ❤️ for Kandara Technical and Vocational College**

*Last Updated: November 2024*
