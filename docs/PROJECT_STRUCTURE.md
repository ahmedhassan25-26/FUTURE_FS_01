# Project Structure Guide

## Directory Organization

### Root Level
- `index.html` - Main entry point
- `README.md` - Project documentation
- `package.json` - Project metadata and dependencies
- `.gitignore` - Git configuration

### `/css` - Stylesheets
- `style.css` - Main stylesheet (responsive, organized by sections)

**Organization in CSS:**
- CSS Variables (colors, fonts, spacing)
- Global Styles
- Header & Navigation
- Sections (Home, About, Education, Services, etc.)
- Responsive Media Queries

### `/js` - JavaScript Files
- `script.js` - Main application logic

**Modules in script.js:**
- Mobile Menu Toggle
- Navigation Link Highlighting
- Sticky Header
- Smooth Scrolling
- Form Handling
- Theme Toggle
- Animations & Observers

### `/assets` - Static Files

#### `/assets/images`
Store all images here:
- Profile pictures
- Project screenshots
- Client testimonials
- Blog featured images

#### `/assets/icons`
Icon assets:
- Custom SVG icons
- Icon sets for services

## Naming Conventions

### HTML
- Use semantic tags: `<header>`, `<section>`, `<footer>`
- ID format: lowercase with hyphens (e.g., `#home`, `#about-me`)
- Class format: BEM naming (e.g., `.btn-primary`, `.service-box`)

### CSS
- Variables: kebab-case (e.g., `--main-color`, `--text-muted`)
- Classes: lowercase with hyphens (e.g., `.header`, `.btn-group`)
- IDs: lowercase with hyphens (e.g., `#menu-icon`, `#theme-toggle`)

### JavaScript
- Variables: camelCase (e.g., `menuIcon`, `navLinks`)
- Functions: camelCase (e.g., `toggleMenu()`, `scrollToSection()`)
- Constants: UPPER_SNAKE_CASE (e.g., `SCROLL_THRESHOLD`)

## File Size Guidelines

- HTML: Keep under 50KB
- CSS: Keep under 100KB (organized by sections)
- JS: Keep under 50KB (single file or modular)
- Images: Optimize before adding (max 500KB each)

## Adding New Sections

1. Add HTML structure in `index.html`
2. Add CSS styles in `css/style.css` (grouped by section)
3. Add JavaScript functionality in `js/script.js` if needed
4. Add responsive design for mobile screens

## Performance Tips

1. **Images**: Use optimized formats (WebP, JPEG, PNG)
2. **CSS**: Use CSS Variables for consistency
3. **JS**: Use event delegation for dynamic elements
4. **Fonts**: Limit to 2-3 font weights
5. **Animations**: Use CSS transitions over JS when possible

## Version Control

- Use meaningful commit messages
- Branch naming: `feature/add-feature`, `fix/bug-fix`
- Keep commits atomic and focused

## Future Enhancements

- [ ] Add blog page with category filtering
- [ ] Implement contact form backend
- [ ] Add project filtering by technology
- [ ] SEO optimization improvements
- [ ] Analytics integration
- [ ] Newsletter subscription
- [ ] Social media feeds integration
