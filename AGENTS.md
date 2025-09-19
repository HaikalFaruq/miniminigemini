# Agent Guidelines for minigemini

## Project Overview
This is a vanilla JavaScript Gemini AI chatbot starter project with HTML/CSS frontend and JavaScript backend integration.

## Build/Lint/Test Commands
- No build process needed - open `starter/index.html` directly in browser
- No package.json or build tools configured
- For testing: Open in browser and verify chatbot interface functionality

## Code Style Guidelines

### JavaScript (ES6+)
- Use `const` for constants, `let` for variables
- camelCase naming: `userMessage`, `appendMessage()`, `chatBox`
- Event listeners with `addEventListener()` syntax
- Arrow functions preferred for callbacks: `() => {}`
- Use template literals for string interpolation when needed

### HTML
- Use semantic HTML5 elements
- Include proper meta tags for viewport and charset
- Self-closing tags: `<meta charset="UTF-8" />`
- Form inputs require proper attributes: `required`, `autocomplete="off"`

### CSS
- Standard CSS (no preprocessors)
- Use flexbox for layouts: `display: flex`, `gap: 10px`
- Consistent spacing units (px for precise layout, % for responsive)
- Color palette: blues (#d1e7ff, #0d6efd), greens (#dff6dd), grays (#f0f2f5, #ddd)
- Border radius: 20px for buttons/inputs, 10px for containers, 5px for smaller elements