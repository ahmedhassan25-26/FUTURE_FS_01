# Contributing Guidelines

## Before You Start

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Test thoroughly in multiple browsers
5. Commit with clear messages: `git commit -m "Add: description of changes"`
6. Push to your fork: `git push origin feature/your-feature`
7. Create a Pull Request

## Code Standards

### HTML
- Validate HTML using W3C validator
- Use semantic HTML tags
- Include proper meta tags
- Ensure accessibility attributes

### CSS
- No hardcoded colors - use CSS Variables
- Mobile-first responsive design
- Comment complex selectors
- Avoid !important unless necessary
- Group related properties

### JavaScript
- No global variables if possible
- Use meaningful names
- Comment complex logic
- Test in multiple browsers
- Handle errors gracefully

## Testing Requirements

- [ ] Works on mobile (iOS & Android)
- [ ] Works on tablets
- [ ] Works on desktop
- [ ] Dark mode toggle works
- [ ] All links functional
- [ ] Forms validate correctly
- [ ] Animations smooth
- [ ] No console errors
- [ ] Performance acceptable

## Documentation

- Update README if changing features
- Add comments for complex code
- Document any new configurations
- Keep docs up to date

## Performance Requirements

- Page load time < 3 seconds
- Lighthouse score > 90
- No unused CSS
- Minimal JavaScript (no unnecessary libraries)

## Accessibility Standards

- WCAG 2.1 Level AA compliance
- Proper color contrast
- Keyboard navigation support
- Screen reader friendly
- Proper heading hierarchy

## Commit Message Format

```
[Type]: [Scope] - [Description]

Types: Add, Fix, Update, Remove, Refactor, Docs
Scope: feature/component name
Description: What changed and why
```

Example:
```
Add: Contact Form - Email validation
Fix: Header - Mobile menu toggle bug
Update: CSS - Color scheme for light mode
```

## Issue Reporting

Include:
- Browser and OS
- Clear steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable
- Console errors (if any)

## Questions?

Open an issue and label it as a question. Maintainers will help!

---

**Thank you for contributing!** 🎉
