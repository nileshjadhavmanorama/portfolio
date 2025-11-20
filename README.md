# Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

- 🎨 Modern and clean design with gradient effects
- 📱 Fully responsive (mobile, tablet, desktop)
- ⚡ Smooth scrolling and animations
- 🎯 Interactive navigation with active section highlighting
- 🌙 Dark mode toggle with theme persistence
- 💼 Sections for About, Skills, Experience, Projects, and Contact
- 📧 Contact form (ready for backend integration)
- 🌐 Social media links integration
- 🖼️ Dynamic Unsplash images for project showcase

## Sections

1. **Hero Section** - Introduction with call-to-action buttons
2. **About** - Personal information and statistics
3. **Skills** - Technical skills organized by category
4. **Experience** - Work experience timeline
5. **Projects** - Featured projects showcase
6. **Contact** - Contact form and information

## Getting Started

1. Open `index.html` in your web browser
2. No build process or dependencies required - it's ready to use!

## Customization

### Update Personal Information

1. **Name and Title**: Edit the hero section in `index.html`
   ```html
   <h1 class="hero-title">Hi, I'm <span class="highlight">Your Name</span></h1>
   <p class="hero-subtitle">Your Title | Your Role</p>
   ```

2. **About Section**: Update the about text in the About section

3. **Skills**: Modify the skill tags in the Skills section
   ```html
   <span class="skill-tag">Your Skill</span>
   ```

4. **Experience**: Update the timeline items with your work experience

5. **Projects**: Add your projects with descriptions and links

6. **Contact Information**: Update email, phone, and location in the Contact section

7. **Social Links**: Update the social media links in the hero and footer sections

### Color Scheme

The color scheme can be customized in `styles.css` by modifying the CSS variables:

```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    --accent-color: #ec4899;
    /* ... more variables */
}
```

### Adding Your Photo

Replace the placeholder in the hero section:
```html
<div class="image-placeholder">
    <img src="your-photo.jpg" alt="Your Name" style="width: 100%; height: 100%; object-fit: cover; border-radius: 50%;">
</div>
```

## File Structure

```
portfolio/
├── index.html      # Main HTML file
├── styles.css      # All styling
├── script.js       # JavaScript functionality
└── README.md       # This file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Future Enhancements

- Add backend integration for contact form
- Add blog section
- Integrate with GitHub API to show repositories
- Add testimonials section
- Implement multi-language support

## License

This project is open source and available for personal and commercial use.

## Contact

For questions or suggestions, feel free to reach out!

---

**Note**: Remember to update all placeholder content with your actual information before deploying!

