# Bridge the Table - Women's Dinner Event Website

A modern, responsive website for "Bridge the Table" - an exclusive Polkadot-sponsored dinner celebrating women leaders in blockchain, finance, and technology.

## 🌟 Features

### Design & User Experience
- **Modern, Elegant Design** - Clean, professional aesthetic with warm color palette
- **Fully Responsive** - Optimized for desktop, tablet, and mobile devices
- **Smooth Animations** - Intersection Observer API for scroll-triggered animations
- **Interactive Elements** - Hover effects, transitions, and micro-interactions
- **Accessibility Focused** - WCAG compliant with keyboard navigation support

### Functionality
- **Mobile Navigation** - Collapsible hamburger menu for mobile devices
- **Smooth Scrolling** - Animated navigation between sections
- **Form Validation** - Real-time client-side validation with error handling
- **Registration System** - Complete application form with success/error states
- **Scroll Effects** - Dynamic navigation bar and scroll progress indicator
- **Performance Optimized** - Lazy loading, debounced events, and efficient animations

### Content Sections
- **Hero Section** - Compelling introduction with call-to-action buttons
- **About** - Event overview and value propositions
- **Speakers** - Featured speaker profiles with professional photos
- **Agenda** - Timeline of evening events with visual timeline
- **Registration** - Application form for exclusive event access
- **Footer** - Event details and sponsor information

## 🚀 Quick Start

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server (optional, but recommended for development)

### Installation
1. **Clone or download** the repository
2. **Open the project** in your preferred code editor
3. **Launch the website**:
   - **Option 1**: Open `index.html` directly in your browser
   - **Option 2**: Use a local server (recommended):
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Node.js (if you have http-server installed)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```
4. **Visit** `http://localhost:8000` in your browser

## 📁 Project Structure

```
bridge-the-table/
├── index.html          # Main HTML file
├── styles.css          # Custom CSS styles and animations
├── script.js           # JavaScript functionality
├── dinnerparty         # Original template file
└── README.md           # Project documentation
```

## 🎨 Design System

### Color Palette
- **Primary Orange**: `#f97316` - Call-to-action buttons and highlights
- **Polkadot Pink**: `#ec4899` - Brand accent and gradients
- **Warm Beige**: `#fef7ed` - Background and neutral tones
- **Warm Gray**: `#78716c` - Text and secondary elements

### Typography
- **Headers**: Playfair Display (serif) - Elegant, sophisticated
- **Body Text**: Montserrat (sans-serif) - Clean, readable
- **Responsive Sizing**: Fluid typography scales across devices

### Layout
- **Mobile-First**: Responsive design starting from 320px
- **Breakpoints**: 
  - Mobile: < 768px
  - Tablet: 768px - 1024px
  - Desktop: > 1024px

## 🛠️ Customization

### Updating Content
1. **Event Details**: Modify the hero section in `index.html`
2. **Speakers**: Update speaker information and photos in the speakers section
3. **Agenda**: Adjust timeline items in the agenda section
4. **Contact Info**: Update footer information and contact details

### Styling Changes
1. **Colors**: Modify CSS variables in `:root` section of `styles.css`
2. **Fonts**: Update Google Fonts links in `index.html` and CSS font families
3. **Layout**: Adjust Tailwind classes or add custom CSS rules

### Functionality Updates
1. **Form Handling**: Update the `submitForm()` function in `script.js`
2. **Animations**: Modify CSS animations or JavaScript intersection observers
3. **Navigation**: Customize mobile menu behavior and scroll effects

## 📱 Browser Support

- **Chrome**: 90+ ✅
- **Firefox**: 88+ ✅
- **Safari**: 14+ ✅
- **Edge**: 90+ ✅
- **Mobile Safari**: iOS 14+ ✅
- **Chrome Mobile**: Android 90+ ✅

## 🚀 Deployment

### Static Hosting (Recommended)
Deploy to any static hosting service:

1. **Netlify**:
   - Drag and drop the project folder
   - Or connect your Git repository for automatic deployments

2. **Vercel**:
   ```bash
   npx vercel --prod
   ```

3. **GitHub Pages**:
   - Push to a GitHub repository
   - Enable Pages in repository settings

4. **AWS S3 + CloudFront**:
   - Upload files to S3 bucket
   - Configure CloudFront distribution

### Traditional Web Hosting
Upload all files to your web server's public directory (usually `public_html` or `www`).

### Custom Domain Setup
1. Configure DNS records to point to your hosting provider
2. Set up SSL certificate (most hosts provide free SSL)
3. Update any absolute URLs if necessary

## 🔧 Development

### Local Development Server
For the best development experience, use a local server to avoid CORS issues and enable proper testing of all features.

### Code Structure
- **HTML**: Semantic markup with accessibility attributes
- **CSS**: Modern CSS with custom properties and animations
- **JavaScript**: ES6+ with modular functions and error handling

### Performance Optimization
- **Images**: Optimized with appropriate formats and sizes
- **CSS**: Minified for production (consider build tools)
- **JavaScript**: Efficient event handling with debouncing/throttling
- **Fonts**: Preloaded for faster rendering

## 📊 Analytics & Tracking

The website includes basic performance monitoring and is ready for analytics integration:

```javascript
// Example Google Analytics integration
if (typeof gtag !== 'undefined') {
    gtag('event', 'page_load_time', {
        value: Math.round(loadTime),
        event_category: 'Performance'
    });
}
```

## 🔒 Security Considerations

- **Form Validation**: Client-side validation (server-side validation required for production)
- **XSS Prevention**: Proper input sanitization needed for production forms
- **HTTPS**: Always use SSL/TLS in production
- **Content Security Policy**: Consider implementing CSP headers

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is created for the Bridge the Table event. Please respect the branding and content when using this template.

## 📞 Support

For technical support or questions about the website:
- **Event Inquiries**: hello@bridgethetable.com
- **Technical Issues**: Open an issue in the repository
- **Development Questions**: Contact the development team

## 🙏 Acknowledgments

- **Polkadot** - Event sponsor and supporter
- **Unsplash** - Professional photography
- **Tailwind CSS** - Utility-first CSS framework
- **Google Fonts** - Typography resources

---

**Built with ❤️ for the Bridge the Table community**

*Connecting women leaders in blockchain, finance, and technology through meaningful conversations and shared experiences.*