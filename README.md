# Advero Spark (PVT) LTD - Company Website Guideline

This document serves as the step-by-step guide and technical guideline for the Advero Spark company website. It covers the project structure, the "Liquid Glass" design system, and instructions on how to maintain or modify the codebase.

## Project Structure
- `index.html`: The main document establishing the structure, content, meta tags, and the WhatsApp floating button.
- `style.css`: The central stylesheet containing all custom styling, including the "Liquid Glass" aesthetic, variables, background animations, and responsive layouts.
- `script.js`: The Javascript file handling client-side interactive features such as smooth scrolling and scroll-triggered fade-up animations.

## Design Concept: Liquid Glass
The website implements a modern "Liquid Glass" aesthetic, which merges standard Glassmorphism with animated, fluid background shapes.

- **Background Palette**: A deep, dark gradient (`#1a1a1a` to `#050505`).
- **Fluid Shapes**: Soft, heavily blurred, circular shapes power the "liquid" backdrop using CSS animations (`@keyframes float`).
- **Glassmorphism Panels**: UI elements (`.glass-container`, `.glass-card`) achieve their frosted look through:
  - Semi-transparent backgrounds: `background: rgba(255, 255, 255, 0.05)`
  - Blur filters: `backdrop-filter: blur(16px)`
  - Subtle borders: `border: 1px solid rgba(255, 255, 255, 0.1)`
  - Deep shadows to elevate the panels from the fluid background.

## Step-by-Step Guide for Modifying the Website

### Step 1: Updating the Content (HTML)
Open `index.html` to customize the text and structure:
- **Navigation**: Modify the `<nav class="glass-nav">` menu to add or remove page routes.
- **Hero & Content Sections**: The primary presentation areas (Hero, About, Services, Process) are clearly divided with `<section>` tags. The text within `<h2>`, `<h3>`, and `<p>` tags can be customized to fit evolving business needs.
- **WhatsApp Button**: Located right before the closing `</body>` tag. To update the contact number, change the international code and number in the `href="https://wa.me/94712003445"` attribute.

### Step 2: Tweaking the Styling (CSS)
Open `style.css` to adjust aesthetics:
- **Theme Colors**: Modify the CSS variables inside the `:root` block at the very top (e.g., `--primary-lime: #F05323;`) to globally shift brand colors.
- **Glass Intensity**: Look for `.glass-card` and `.glass-container` to increase or decrease the transparency (`rgba` opacity values) and blur properties (`backdrop-filter`).
- **Background Liquid Shapes**: Adjust `.shape-1`, `.shape-2`, and `.shape-3` classes to alter the size, colors, animations, and positions of the fluid floating objects floating behind the glass layout.

### Step 3: Changing Interactive Behaviors (JS)
Open `script.js` to modify dynamic behaviors:
- **Smooth Navigation Scrolling**: The top block intercepts clicks on anchor tags (`href="#..."`) and ensures a clean, smooth scroll behavior to the target section ID.
- **Scroll Appear Animations**: The script uses an `IntersectionObserver`. When UI elements like `.glass-card` enter the browser viewport, it appends a `visible` class. To adjust the timing or physical distance of the fade, look for `.fade-up` in `style.css`.

## How to Run the Website Locally
Since this project is perfectly self-contained as a static HTML/CSS/JS frontend application, no build tools, web servers, or package managers (like npm) are strictly necessary.
- To view the site, simply open `index.html` directly in any modern web browser like Chrome, Firefox, or Edge.
