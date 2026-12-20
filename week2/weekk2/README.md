# Web Development Portfolio — Week 2 (Style It with CSS)

**Developer:** Sivaprasath K (`skathiresan345@gmail.com`)  
**Repository:** [YUVA-Web-Development-Internship](https://github.com/Sivaprasath-200/YUVA-Web-Development-Internship)  
**Internship:** YuvaIntern — Web Development Winter Internship (Week 2)

## Overview
Builds directly on the Week 1 semantic HTML5 portfolio (`index.html`) by adding a responsive external stylesheet (`style.css`) with a unified colour scheme, Google Fonts, spacing, `:hover` transitions, CSS Grid cards, and mobile media queries.

## Visual Design System
- **Colour Palette:** Deep Navy (`#0B2545`), Deep Teal (`#0F4C5C`), Emerald Green (`#059669`), Emerald Dark (`#047857`), Soft Slate BG (`#F1F5F9`), White Surface (`#FFFFFF`), Charcoal Text (`#1F2937`).
- **Google Fonts:** `Lato` (headings/buttons) paired with `Noto Sans` (body/forms).
- **Layout:** Flexbox header/navigation + 3-column CSS Grid (`.projects-grid`) collapsing to 2 columns (`<= 900px`) and 1 column (`<= 640px`).
- **Interactive States:** Smooth `:hover` and `:focus-visible` transitions on navigation pills, project cards (elevation + border highlight), buttons, and footer links.

## Responsive Testing Breakpoints
1. **Desktop / Laptop (`1280px`):** 3 project cards side by side; horizontal nav bar.
2. **Phone 1 (`390 × 844px`):** Single-column stacked cards; full-width contact form & buttons; zero horizontal overflow.
3. **Phone 2 (`360 × 800px`):** Compact avatar, tighter nav pill padding, wrapped links with no clipping.

## Fixes Applied During Responsive Review
- Replaced hardcoded Week 1 `<br>` form spacing with `.form-group` block margins and `width: 100%; box-sizing: border-box;` so `<textarea cols="40">` never overflows on 360px phones.
- Added `width: 100%; height: auto;` on `.project-card img` so 320px banners shrink cleanly inside padded phone cards.
- Added `@media (max-width: 400px)` for compact 360px Android screens.

## How to Run Locally
1. Keep `index.html`, `style.css`, and `images/` together inside `week2/`.
2. Open `index.html` in Google Chrome (or VS Code Live Server).
3. Press `F12` → Toggle Device Toolbar (`Ctrl+Shift+M`) to test `390×844` and `360×800`.
