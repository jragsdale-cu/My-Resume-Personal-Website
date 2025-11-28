# John Ragsdale - Professional Portfolio Website

A modern, responsive portfolio website showcasing professional experience, expertise, and achievements in credit union operations leadership.

## Features

### Design & User Experience
- **Modern, Clean Design**: Minimalist layout following 2025 web design trends
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Smooth Animations**: Elegant scroll animations and transitions
- **Intuitive Navigation**: Sticky navigation with active section highlighting
- **Professional Color Scheme**: Navy blue and gray palette for a corporate feel

### Content Sections
1. **Hero Section**: Eye-catching introduction with name, title, and call-to-action
2. **About**: Professional summary and contact information
3. **Expertise**: Grid showcase of 9 core competencies
4. **Experience**: Timeline view of professional career progression
5. **Achievements**: Highlight reel of key metrics and accomplishments
6. **Credentials**: Certifications, affiliations, and publications
7. **Contact**: Multiple contact methods with interactive cards

### Technical Features
- Semantic HTML5 structure for better SEO
- CSS custom properties for easy theme customization
- Vanilla JavaScript (no dependencies)
- Optimized for performance and accessibility
- Print-friendly styling

## File Structure

```
My-Resume-Personal-Website/
├── index.html          # Main HTML structure
├── styles.css          # CSS styling and responsive design
├── script.js           # Interactive JavaScript features
└── README.md          # Project documentation
```

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (ES6+)**: Interactive features and animations
- **Google Fonts**: Inter font family for clean typography

## Quick Start

### Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/jragsdale-cu/My-Resume-Personal-Website.git
   cd My-Resume-Personal-Website
   ```

2. Open `index.html` in your web browser:
   ```bash
   # On macOS
   open index.html

   # On Linux
   xdg-open index.html

   # On Windows
   start index.html
   ```

3. Or use a local development server:
   ```bash
   # Using Python 3
   python -m http.server 8000

   # Using Node.js http-server (install first: npm install -g http-server)
   http-server

   # Using PHP
   php -S localhost:8000
   ```

   Then navigate to `http://localhost:8000` in your browser.

## Deployment Options

### GitHub Pages (Recommended)

1. Push your code to GitHub
2. Go to repository Settings > Pages
3. Select branch (usually `main`) and root folder
4. Click Save
5. Your site will be live at `https://[username].github.io/My-Resume-Personal-Website/`

### Netlify

1. Sign up at [netlify.com](https://www.netlify.com)
2. Drag and drop the project folder
3. Your site will be deployed instantly with a custom URL

### Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in the project directory
3. Follow the prompts
4. Site will be deployed with automatic HTTPS

### Traditional Web Hosting

Upload all files to your web hosting via FTP:
- index.html
- styles.css
- script.js

## Customization Guide

### Changing Colors

Edit the CSS custom properties in `styles.css`:

```css
:root {
    --primary-color: #1e3a8a;     /* Main brand color */
    --accent-color: #0ea5e9;      /* Accent highlights */
    --text-primary: #1f2937;      /* Main text */
    --text-secondary: #6b7280;    /* Secondary text */
}
```

### Updating Content

1. **Personal Information**: Edit the hero section in `index.html`
2. **Experience**: Modify the timeline items in the experience section
3. **Achievements**: Update the achievement cards with your metrics
4. **Contact Details**: Change email, phone, and LinkedIn in multiple sections

### Adding Sections

Follow the existing section structure:

```html
<section id="new-section" class="new-section">
    <div class="container">
        <h2 class="section-title">Section Title</h2>
        <!-- Your content here -->
    </div>
</section>
```

Add corresponding CSS in `styles.css` and update navigation in `index.html`.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Optimizations

- Minimal external dependencies (only Google Fonts)
- Optimized CSS with no unused styles
- Efficient JavaScript with throttled scroll events
- Lazy loading for animations (IntersectionObserver API)

## Accessibility Features

- Semantic HTML structure
- ARIA labels for interactive elements
- Keyboard navigation support
- High contrast text for readability
- Focus indicators for keyboard users

## SEO Features

- Meta descriptions and keywords
- Semantic HTML5 elements
- Descriptive alt text (ready for images)
- Clean, crawlable structure
- Fast load times

## Future Enhancements

Consider adding:
- [ ] Professional headshot photo
- [ ] Blog section for thought leadership articles
- [ ] Portfolio/case studies section
- [ ] Testimonials from colleagues or clients
- [ ] Contact form with backend integration
- [ ] Dark mode toggle
- [ ] Analytics integration (Google Analytics)
- [ ] Downloadable PDF resume

## License

This project is private and proprietary. All rights reserved.

## Contact

**John Ragsdale**
VP of Operations
Email: john.ragsdale.cu@outlook.com
Phone: 470-265-8141
LinkedIn: [linkedin.com/in/john-ragsdale-cu](https://www.linkedin.com/in/john-ragsdale-cu)

---

Built with modern web technologies and best practices for 2025.
