# Aashika K.C - Personal Portfolio Website

A modern, responsive personal portfolio website for Aashika K.C, a BSc CSIT student from Kathmandu, Nepal.

## Features

- **Modern Design**: Clean, professional layout with soft colors
- **Mobile Responsive**: Optimized for all device sizes
- **Interactive Elements**: Smooth animations and hover effects
- **Certificate Gallery**: Clickable thumbnails with modal view
- **Professional Sections**: Hero, About, Skills, Education, Certifications, Projects, Resume, Contact

## Setup Instructions

### 1. Add Your Images

Replace the placeholder image references with your actual images:

- `profile-photo.jpg` - Your professional profile photo (recommended: 400x400px, square)
- `cert1.jpg`, `cert2.jpg`, `cert3.jpg` - Your certificate images
- `project1.jpg`, `project2.jpg`, `project3.jpg` - Project screenshots or mockups

### 2. Add Your Resume

- Create a PDF version of your resume and save it as `Aashika_KC_Resume.pdf`

### 3. Update Personal Information

Edit the `index.html` file to update:

- **Contact Information**: Update email address in the contact section
- **Social Links**: Add your actual social media profiles (LinkedIn, GitHub, etc.)
- **Project Links**: Add links to your GitHub repositories and live demos
- **About Me**: Customize the about section with your personal story
- **Skills**: Update skills and proficiency levels based on your experience
- **Education**: Add your specific college/university information
- **Certifications**: Update with your actual certifications and workshops

### 4. Customize Content

#### Hero Section
- Update the hero summary to reflect your personality and goals
- Adjust the location if needed

#### Skills Section
- Add or remove skills based on your expertise
- Update proficiency levels (beginner/intermediate)
- Consider adding new skill categories

#### Projects Section
- Replace with your actual projects
- Add proper descriptions and technologies used
- Link to GitHub repositories and live demos

### 5. Color Customization

The website uses CSS variables for easy customization. Edit the `:root` section in `styles.css`:

```css
:root {
    --primary-color: #667eea;    /* Main brand color */
    --secondary-color: #764ba2;   /* Secondary brand color */
    --accent-color: #f093fb;      /* Accent color for gradients */
    /* ... other variables */
}
```

### 6. Social Media Integration

Update the social media links in the contact section:

```html
<div class="social-links">
    <a href="https://linkedin.com/in/yourprofile" class="social-link"><i class="fab fa-linkedin"></i></a>
    <a href="https://github.com/yourusername" class="social-link"><i class="fab fa-github"></i></a>
    <a href="https://twitter.com/yourusername" class="social-link"><i class="fab fa-twitter"></i></a>
    <a href="https://instagram.com/yourusername" class="social-link"><i class="fab fa-instagram"></i></a>
</div>
```

## File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── script.js           # JavaScript functionality
├── README.md           # This file
├── profile-photo.jpg   # Your profile photo (to be added)
├── Aashika_KC_Resume.pdf # Your resume PDF (to be added)
├── cert1.jpg          # Certificate images (to be added)
├── cert2.jpg
├── cert3.jpg
├── project1.jpg       # Project images (to be added)
├── project2.jpg
└── project3.jpg
```

## Sections Included

1. **Hero Section** - Profile photo, name, role, and introduction
2. **About Me** - Personal story and growth mindset
3. **Technical Skills** - Programming languages, web technologies, tools
4. **Education** - Academic background with timeline
5. **Certifications & Workshops** - Interactive certificate gallery
6. **Projects** - Showcase of academic and personal projects
7. **Resume** - Downloadable PDF resume
8. **Contact** - Email and social media links

## Design Features

- **Typography**: Poppins font for modern, clean readability
- **Color Scheme**: Professional blue and purple gradients
- **Animations**: Smooth fade-ins and hover effects
- **Mobile First**: Responsive design that works on all devices
- **Accessibility**: Keyboard navigation and screen reader friendly

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Customization Tips

1. **Keep it honest**: Represent your current skill level accurately
2. **Update regularly**: Add new projects and certifications as you grow
3. **Professional tone**: Suitable for internships and entry-level positions
4. **Mobile testing**: Always test on mobile devices
5. **Fast loading**: Optimize images for web (recommended: under 500KB each)

## Next Steps

1. Add your personal content
2. Upload your images
3. Test on different devices
4. Consider hosting on platforms like GitHub Pages, Netlify, or Vercel
5. Share the portfolio URL on your resume and social profiles

Good luck with your portfolio and career journey!