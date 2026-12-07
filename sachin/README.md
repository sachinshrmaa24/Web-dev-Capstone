# Crestline Estates — Real Estate Listing Platform (Lab 5)

A responsive static real estate web application built with pure **HTML5** and **CSS3** for Web Dev I Lab Assignment 5.

## Theme & Sections
- **Theme:** Real Estate Listing Platform
- **Sections Implemented:**
  - Skip link and sticky header with internal links (`<header>`, `<nav>`)
  - Full-width hero banner with entrance animation and call-to-action buttons (`<section>`)
  - Filter sidebar and property listing cards (`<aside>`, `<section>`, `<article>`)
  - Market highlights metrics (`<section>`, `<article>`)
  - Featured advisor profile (`<section>`, `<article>`)
  - Property viewing inquiry form (`<form>` with labels, required attributes, and placeholders)
  - Footer with navigation links, SVG icons, and copyright (`<footer>`)

## Layout Techniques & Breakpoints
- **Layout:** CSS Flexbox for header, navigation, card price headers, and footer alignment; CSS Grid for property listings, market stats, advisor card, and form rows; `:root` variables and relative units (`rem`, `%`, `clamp()`).
- **Breakpoints:**
  - Desktop (`>= 1024px`): Sidebar + 3-column property grid and 4-column highlights.
  - Tablet (`<= 1023px` and `<= 768px`): Stacked filter sidebar, 2-column cards at `<= 1023px`, and single-column layout with stacked header at `<= 768px`.
  - Mobile (`<= 480px`): Compact spacing, full-width hero buttons, and streamlined form padding.

## How to View Locally
1. Place the image assets inside `images/` (`hero-estate.png`, `prop-villa.png`, `prop-apartment.png`, `prop-townhouse.png`, `agent-profile.png`).
2. Open `index.html` in a web browser or run it via VS Code **Live Server**.