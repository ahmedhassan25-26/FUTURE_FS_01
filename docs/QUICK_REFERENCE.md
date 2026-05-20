# Quick Reference

## File Paths

| Purpose | Path |
|---------|------|
| HTML File | `index.html` |
| Stylesheet | `css/style.css` |
| JavaScript | `js/script.js` |
| Images | `assets/images/` |
| Icons | `assets/icons/` |
| Documentation | `docs/` |

## Common CSS Variables

Update in `css/style.css`:

```css
:root {
    --bg-color: #0a0a0f;              /* Background */
    --secondary-bg-color: #111117;    /* Secondary Background */
    --card-bg: #15151f;               /* Card Background */
    --text-color: #ffffff;            /* Text Color */
    --text-muted: #a0a0b0;            /* Muted Text */
    --main-color: #3b82f6;            /* Accent Color */
    --main-glow: rgba(59, 130, 246, 0.4);  /* Accent Glow */
}
```

## Quick CSS Edits

### Change Primary Color
Search & replace in `style.css`:
- `#3b82f6` → your color

### Change Font
Search & replace in `style.css`:
- `'Inter'` → your font name

### Change Section Padding
Edit in `style.css`:
```css
section {
    padding: 10rem 8% 8rem;  /* Adjust these values */
}
```

## Important JavaScript Events

| Event | Handler | Purpose |
|-------|---------|---------|
| Scroll | `window.addEventListener('scroll')` | Active link, sticky header |
| Click | `#menu-icon` | Mobile menu toggle |
| Click | `#theme-toggle` | Dark/Light mode |
| Submit | `#contactForm` | Contact form validation |

## HTML ID Reference

Link sections in navigation:
- `#home` - Home section
- `#about` - About section
- `#education` - Education/Journey
- `#services` - Services offered
- `#skills` - Technical skills
- `#testimonials` - Client testimonials
- `#projects` - Portfolio projects
- `#blog` - Blog articles
- `#contact` - Contact form

## CSS Classes Reference

| Class | Purpose |
|-------|---------|
| `.btn-primary` | Primary button (blue) |
| `.btn-outline` | Outline button |
| `.heading` | Section heading |
| `.service-box` | Service card |
| `.project-card` | Project card |
| `.testimonial-item` | Testimonial card |
| `.timeline-item` | Timeline item |
| `.active` | Active state |

## Responsive Breakpoints

```css
/* Mobile First Approach */
Mobile first: Design for mobile, then add larger screens

/* Breakpoints */
768px - Tablet
1024px - Laptop
1366px - Desktop
```

## Performance Checklist

- [ ] Images optimized and under 500KB
- [ ] No unused CSS
- [ ] Minimal JavaScript
- [ ] No console errors
- [ ] Page loads under 3 seconds
- [ ] Mobile responsive
- [ ] Dark/Light mode working

## Useful Commands

```bash
# Start local server (Python 3)
python -m http.server 8000

# Start local server (Node.js)
npx http-server

# Git commands
git add .
git commit -m "Your message"
git push origin main
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| CSS not loading | Check path: `css/style.css` |
| JS not working | Check path: `js/script.js` |
| Images not showing | Check path: `assets/images/` |
| Styles conflicting | Use more specific selectors |
| Mobile looks broken | Check media queries |

## External Resources

- [MDN Web Docs](https://developer.mozilla.org/)
- [CSS Tricks](https://css-tricks.com/)
- [JavaScript Info](https://javascript.info/)
- [Accessibility Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [Web Performance](https://web.dev/performance/)

## Color Palette

### Dark Mode
- Primary: `#3b82f6` (Blue)
- Dark BG: `#0a0a0f`
- Light Text: `#ffffff`
- Muted Text: `#a0a0b0`

### Light Mode
- Primary: `#3b82f6` (Blue)
- Light BG: `#f8fafc`
- Dark Text: `#0f172a`
- Muted Text: `#475569`

## Font Stack

Primary: `'Inter', -apple-system, sans-serif`

Font weights:
- 300: Light
- 400: Regular
- 500: Medium
- 600: Semibold
- 700: Bold
- 800: Extrabold

---

**Need help?** Check the docs folder or open an issue!
