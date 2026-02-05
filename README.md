# Personal Portfolio Website

A clean, modern, and responsive personal portfolio website built with HTML, CSS, and JavaScript.

## Features

- ✅ Single page layout with smooth scrolling navigation
- ✅ Professional and minimal design
- ✅ Light/Dark mode toggle with localStorage persistence
- ✅ Fully responsive design (mobile-first approach)
- ✅ Smooth animations and hover effects
- ✅ Contact form with validation
- ✅ Skills section with animated progress bars
- ✅ Projects showcase with cards
- ✅ Social media links
- ✅ Resume download functionality

## Sections Included

1. **Hero Section** - Name, title, intro, and profile image
2. **About Me** - Background, skills, and statistics
3. **Skills** - Technical skills with progress bars and icons
4. **Projects** - Portfolio projects with images and links
5. **Contact** - Contact form and social links
6. **Footer** - Copyright information

## Customization Guide

### 1. Personal Information
Edit the following in `index.html`:

- **Line 6**: Change page title
- **Line 15**: Update navigation logo (your initials)
- **Line 26**: Your name in hero section
- **Line 27**: Your professional title
- **Line 28**: Your introduction text
- **Line 31**: Update resume file path
- **Line 34**: Add your profile image path

### 2. About Section
- **Lines 42-44**: Update your background story
- **Lines 46-52**: Modify statistics (years experience, projects, clients)

### 3. Skills Section
- **Lines 60-105**: Modify skills, icons, and progress percentages
- Add/remove skill items as needed

### 4. Projects Section
- **Lines 113-175**: Replace with your actual projects
- Update project images, descriptions, tech stacks, and links

### 5. Contact Information
- **Line 185**: Your email address
- **Line 189**: Your phone number
- **Line 193**: Your location
- **Lines 197-200**: Your social media links

### 6. Footer
- **Line 226**: Update copyright with your name and current year

## File Structure

```
portfolio/
├── index.html          # Main HTML file
├── css/
│   └── style.css      # Styles and responsive design
├── js/
│   └── script.js      # Interactive functionality
├── images/
│   ├── profile.jpg    # Your profile picture
│   ├── project1.jpg   # Project screenshots
│   ├── project2.jpg
│   └── project3.jpg
└── resume.pdf         # Your resume file
```

## Required Images

Add these images to the `images/` folder:

1. **profile.jpg** - Your professional headshot (recommended: 400x400px, square)
2. **project1.jpg** - Screenshot of your first project
3. **project2.jpg** - Screenshot of your second project  
4. **project3.jpg** - Screenshot of your third project

## Resume File

Add your resume as `resume.pdf` in the root directory for the download functionality.

## Color Customization

To change the color scheme, modify these CSS variables in `style.css` (lines 2-12):

```css
:root {
    --primary-color: #667eea;    /* Main brand color */
    --secondary-color: #764ba2;  /* Secondary brand color */
    --accent-color: #f093fb;     /* Accent color */
    /* ... other colors */
}
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance Features

- Optimized CSS with minimal animations
- Throttled scroll events for better performance
- Lazy loading animations with Intersection Observer
- Efficient DOM manipulation

## Deployment

1. Upload all files to your web hosting service
2. Ensure the folder structure is maintained
3. Update any absolute paths if necessary
4. Test all functionality after deployment

## License

This project is open source and available under the MIT License.

---

**Note**: Remember to replace all placeholder content with your actual information before deploying!