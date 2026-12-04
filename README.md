# Accessible Developer Portfolio (HTML5 Semantic Structure & Accessibility)

Multi-page personal portfolio built with semantic HTML5 landmarks, WCAG-aligned accessibility practices, SEO meta tags, a keyboard-navigable contact form, and responsive CSS3 layout architecture with light/dark theme support.

## Pages & Structure

- `index.html` — Overview, core engineering focus areas, availability note, and theme toggle control
- `projects.html` — Project showcase cards in a responsive grid layout
- `contact.html` — Accessible contact form with explicit `<label>` bindings, helper text, and keyboard focus support
- `styles.css` — Shared styling with custom CSS variables (`:root` and `body.dark-theme`), CSS Grid and Flexbox layouts, mobile-first media queries, and visible `:focus-visible` outlines

## Key Accessibility & SEO Features

- Semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`)
- Skip-to-content link and logical heading hierarchy (`<h1>` -> `<h2>` -> `<h3>`)
- Full `Tab` / `Shift+Tab` keyboard navigation and clear focus indicators
- Light/dark theme switcher persisted via `localStorage` with high-contrast color variables
- Mobile-first responsive layout using CSS Grid, Flexbox, and breakpoint media queries
- SEO meta descriptions, Open Graph tags, and proper `lang="en"` attribute