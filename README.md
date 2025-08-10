# IntelliTech Solutions Website

A modern, responsive website for an AI and IoT services company specializing in Agentic AI, Generative AI, and Internet of Things solutions.

## 🚀 Features

- **Modern Design**: Clean, professional design with smooth animations and gradients
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Interactive Elements**: Hover effects, smooth scrolling, and dynamic animations
- **Google Forms Integration**: Contact form that sends emails to specified address
- **SEO Optimized**: Proper meta tags, semantic HTML, and structured content
- **Performance Optimized**: Efficient CSS and JavaScript for fast loading

## 📁 Project Structure

```
ai-iot-website/
├── index.html              # Homepage
├── about.html              # About Us page
├── services.html           # Services page
├── industries.html         # Industries page
├── contact.html            # Contact page with form
├── css/
│   └── styles.css          # Main stylesheet
├── js/
│   └── script.js           # JavaScript functionality
├── images/                 # Images folder (placeholder)
└── README.md              # Documentation
```

## 🎨 Design Features

### Color Scheme
- Primary Gradient: `#667eea` to `#764ba2`
- Accent Colors: `#ffeaa7`, `#fab1a0`
- Background: `#f8f9ff` for sections
- Text: `#333` primary, `#666` secondary

### Typography
- Font Family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
- Responsive font sizes with rem units
- Proper line heights for readability

### Animations
- Floating elements in hero section
- Fade-in animations for content sections
- Hover effects on cards and buttons
- Smooth scrolling navigation

## 🛠️ Setup Instructions

### 1. File Structure Setup
Create the following folder structure on your computer:

```
ai-iot-website/
├── css/
├── js/
└── images/
```

### 2. File Creation
Copy each file's content from the provided code into the respective files:

1. Create `index.html` and paste the homepage content
2. Create `about.html` and paste the about page content
3. Create `services.html` and paste the services content
4. Create `industries.html` and paste the industries content
5. Create `contact.html` and paste the contact page content
6. Create `css/styles.css` and paste the CSS content
7. Create `js/script.js` and paste the JavaScript content

### 3. Google Forms Integration

To set up the contact form to send emails to `tututemporary4@gmail.com`:

1. **Create a Google Form:**
   - Go to [Google Forms](https://forms.google.com)
   - Create a new form with these fields:
     - Name (Short answer)
     - Email (Short answer)
     - Company (Short answer)
     - Phone (Short answer)
     - Industry (Multiple choice)
     - Service Interest (Multiple choice)
     - Budget Range (Multiple choice)
     - Timeline (Multiple choice)
     - Project Description (Paragraph)
     - How did you hear about us? (Multiple choice)

2. **Configure Form Settings:**
   - Go to Settings → Responses
   - Enable "Collect email addresses"
   - Set up email notifications to `tututemporary4@gmail.com`

3. **Get Form URLs:**
   - Click "Send" → "Link" to get the form URL
   - For embedded form, use the embed code
   - For direct submission, inspect the form to get field IDs

4. **Update contact.html:**
   Replace the placeholder form URL and field IDs in `contact.html` with your actual Google Form details.

### 4. Customization

#### Changing Company Information
Update the following in all HTML files:
- Company name: "IntelliTech" (currently used throughout)
- Email: `hello@intellitech.com`
- Phone: `+1 (555) 123-4567`
- Address: San Francisco, CA details

#### Modifying Content
- **Services**: Edit the services sections in `services.html`
- **Industries**: Update industry information in `industries.html`
- **About**: Modify company story in `about.html`
- **Contact**: Update contact information and office locations

#### Styling Changes
Edit `css/styles.css` to modify:
- Colors (search for color codes like `#667eea`)
- Fonts (update font-family declarations)
- Spacing (modify padding and margin values)
- Layout (adjust grid templates and flexbox properties)

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: Below 768px

The website uses CSS Grid and Flexbox for responsive layouts that automatically adapt to different screen sizes.

## 🌟 Key Features Explained

### Hero Section
- Gradient background with floating animated icons
- Call-to-action buttons
- Responsive typography

### Navigation
- Fixed header with blur effect on scroll
- Mobile hamburger menu
- Smooth scroll to sections

### Service Cards
- Hover animations and transform effects
- Icon integration with Font Awesome
- Responsive grid layout

### Contact Form
- Integrated with Google Forms
- Email notification to specified address
- Form validation and success handling

### Animations
- CSS animations for floating elements
- JavaScript-triggered animations on scroll
- Hover effects throughout the site

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📈 Performance Optimizations

- Minified CSS (can be further optimized)
- Optimized images (when added)
- Lazy loading ready
- Efficient JavaScript
- CDN resources for external libraries

## 🚀 Deployment

### Option 1: Simple Hosting
Upload all files to any web hosting service:
- Shared hosting (cPanel, etc.)
- GitHub Pages
- Netlify
- Vercel

### Option 2: Local Testing
1. Open `index.html` in a web browser
2. For full functionality, use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx http-server
   ```

## 📝 Maintenance

### Regular Updates
- Update service descriptions as offerings evolve
- Add new case studies and testimonials
- Update technology stack information
- Refresh contact information

### Content Management
- Industry pages can be expanded with new sectors
- Service pages can include new AI/IoT offerings
- About page can be updated with team growth

## 🎯 SEO Optimization

The website includes:
- Semantic HTML structure
- Meta descriptions for each page
- Proper heading hierarchy (H1, H2, H3, etc.)
- Alt attributes ready for images
- Clean URLs
- Fast loading times

## 🔒 Security Considerations

- No sensitive data stored in frontend
- Form submissions go through Google Forms (secure)
- External resources loaded from trusted CDNs
- No inline scripts (except for Google Forms integration)

## 🤝 Support

For questions about implementation or customization:
1. Check this README for common setup issues
2. Validate HTML/CSS using online validators
3. Test responsiveness using browser dev tools
4. Ensure all file paths are correct

## 📄 License

This website template is provided for use in creating professional business websites. Modify as needed for your specific business requirements.

---

**Built with modern web technologies for optimal performance and user experience.**