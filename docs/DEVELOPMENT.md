# Development Guidelines

## Setup

1. Clone the repository
2. Open project folder in your code editor
3. No build process required - open `index.html` in browser directly

## Local Development Server

Run a local server for development (recommended):

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js
npx http-server
```

Then visit: `http://localhost:8000`

## Browser DevTools

Use browser developer tools to:
- Inspect HTML structure
- Debug CSS (check computed styles)
- Debug JavaScript (set breakpoints, watch variables)
- Test responsive design (device emulation)
- Check network performance

## Code Style

### HTML
- Use 4 spaces for indentation
- Use semantic HTML tags
- Include alt text for all images
- Use lowercase for tags and attributes

### CSS
- Use 4 spaces for indentation
- Group related properties together
- Use CSS Variables for theme colors
- Follow mobile-first approach
- Comment section headers

### JavaScript
- Use 4 spaces for indentation
- Use meaningful variable names
- Comment complex logic
- Use const/let instead of var
- Avoid global variables when possible

## Testing Checklist

- [ ] Desktop browsers (Chrome, Firefox, Safari, Edge)
- [ ] Mobile devices (iOS, Android)
- [ ] Tablet devices
- [ ] Responsive design breakpoints
- [ ] Dark/Light mode toggle
- [ ] Form validation
- [ ] Navigation links
- [ ] Smooth scrolling
- [ ] Image loading
- [ ] Page load time

## Common Tasks

### Add a New Project

1. Edit `index.html` - Add project card in projects section
2. Add project image to `/assets/images`
3. Update project links and descriptions

### Update Skills

1. Edit `index.html` - Update skill items and progress bars
2. Adjust skill percentages in progress-bar divs

### Change Colors

1. Edit `css/style.css` - Update CSS Variables in `:root`
2. Test in both dark and light modes

### Update Social Links

1. Edit `index.html` - Update href attributes in social icons
2. Ensure links are correct and open in new tabs

## Debugging Tips

### White screen / Nothing showing
- Check browser console for errors
- Verify file paths are correct
- Check CSS file path in HTML

### Styles not applying
- Clear browser cache (Ctrl+Shift+Delete)
- Check CSS specificity
- Verify CSS file is linked correctly

### JavaScript not working
- Check browser console for errors
- Verify JavaScript file is linked
- Check selector names match HTML IDs/classes

### Images not showing
- Verify image path is correct
- Check file name capitalization
- Ensure image file exists in `/assets/images`

## Performance Optimization

1. **Minify CSS/JS** for production
2. **Optimize images** - Use tools like TinyPNG
3. **Use CDN** for external libraries (already done)
4. **Lazy load images** - Already implemented
5. **Remove unused code** before deployment

## Deployment

### GitHub Pages
1. Push to GitHub
2. Enable Pages in repository settings
3. Select main branch as source

### Other Hosting
1. Upload all files to your hosting
2. Set `index.html` as default document
3. Ensure file permissions are correct

## Contact Form

To enable actual email sending:
1. Use a service like Formspree, EmailJS, or similar
2. Update form action in `index.html`
3. Keep API keys secure (use environment variables)
