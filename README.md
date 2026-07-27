# Responsive Web Design Implementation Report

## 1. Overview & Objectives
This project implements a fully responsive web application designed from scratch for Week 2. The primary objective was to ensure the interface dynamically adapts across desktop, tablet, and mobile device viewports without horizontal scrolling, clipping, or content overlap.

## 2. Responsive Layout Strategies
- **Fluid Grids:** Used CSS Grid with dynamic sizing patterns like `repeat(auto-fit, minmax(280px, 1fr))` for services, allowing elements to reflow naturally as screen width alters.
- **Fluid Media & Images:** Applied global styling constraints (`max-width: 100%`, `height: auto`, `object-fit: cover`, and `aspect-ratio`) to prevent image overflow and maintain correct image proportions.
- **Fluid Typography:** Implemented CSS `clamp()` functions (e.g., `font-size: clamp(2rem, 4vw + 1rem, 3.25rem)`) for major headings, allowing typography to scale continuously with the viewport size without needing discrete font adjustments at every breakpoint.

## 3. Viewport Breakpoints & Adjustments
1. **Desktop Viewport (> 992px):** Two-column hero section with side-by-side content and image; three-column gallery layout.
2. **Tablet Viewport (768px - 992px):** Hero section shifts into a single column with media prioritized on top; gallery reflows from 3 columns down to 2 columns.
3. **Mobile Viewport (< 768px):** Gallery collapses into a single-column stacked arrangement; primary call-to-action buttons convert to full-width touches; navigation links collapse into a clean, compact layout.

## 4. Challenges & Solutions
- **Challenge:** Managing aspect ratios of dynamic hero images when converting between multi-column and single-column layouts.
- **Solution:** Integrated explicit CSS `aspect-ratio` rules alongside `object-fit: cover` to preserve structural container height without distorting image features.
