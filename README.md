# Portfolio Website

A professional portfolio website showcasing skills, education, projects, and contact information.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean and professional design with smooth animations
- **Sections Included**:
  - Hero section with photo placeholder
  - About section
  - Education timeline
  - Skills showcase
  - Projects portfolio (4 projects)
  - Contact information with GitHub and LinkedIn links
  - Hobbies and Languages

## Projects Included

1. **YouTube Clone** - Full-featured video platform clone
2. **Quiz Application** - Interactive quiz with scoring
3. **Login Page** - Secure authentication page
4. **Anti-Fire Sensing Robot** - IoT-based fire detection system

## How to Use

1. Open `index.html` in your web browser
2. To add your photo:
   - Click on the photo placeholder in the hero section
   - Select an image file from your computer
   - The image will be displayed automatically

## Customization

### Update GitHub and LinkedIn URLs

Edit the URLs in `script.js`:

```javascript
const githubUrl = 'https://github.com/yourusername'; // Replace with your GitHub URL
const linkedinUrl = 'https://linkedin.com/in/yourprofile'; // Replace with your LinkedIn URL
```

### Update Project Links

Edit the project links in `index.html` for each project card:

```html
<a href="your-github-repo-url" class="project-link" target="_blank">
    <i class="fab fa-github"></i> Code
</a>
<a href="your-live-demo-url" class="project-link" target="_blank">
    <i class="fas fa-external-link-alt"></i> Live
</a>
```

## File Structure

```
portfolio/
├── index.html      # Main HTML file
├── styles.css      # CSS styling
├── script.js       # JavaScript functionality
└── README.md       # This file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- JavaScript (Vanilla JS)
- Font Awesome Icons

## License

This project is open source and available for personal use.

