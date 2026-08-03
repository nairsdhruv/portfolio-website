# Personal Portfolio Website

## Overview

This project is a responsive personal portfolio website developed using **HTML5** and **CSS3**. The primary objective of the website is to present personal information, showcase projects, and provide visitors with a simple way to make contact. The design follows a minimal, coffee-inspired aesthetic that emphasizes readability, clean layouts, and subtle visual interactions instead of excessive animations or complex graphics.

The website is fully responsive and adapts to desktops, tablets, and mobile devices using CSS media queries. Semantic HTML elements have been used throughout the project to improve accessibility, maintainability, and compliance with modern web standards.

---

## Design Rationale

The overall visual design is inspired by warm coffee tones to create a calm and welcoming appearance. Rather than using the common dark "tech" theme found in many portfolio websites, this project uses earthy colours that provide a softer and more elegant user experience.

### Colour Palette

| Variable | Colour | Purpose |
|----------|---------|---------|
| `--bg` | `#F6F1EB` | Website background |
| `--dark` | `#38220F` | Navigation bar, buttons, contact header |
| `--brown` | `#967A56` | Hero section and contact background |
| `--light` | `#DBC1AC` | Navigation text |
| `--footer` | `#ECE0D1` | Footer and hover backgrounds |

The colour palette was referenced from a coffee-themed design inspiration:
https://share.google/h8pUfQHdZJOxlUX2e

### Typography

The website uses two Google Fonts:

- **Cormorant Garamond** – used for headings and navigation to provide a classic and elegant appearance.
- **Manrope** – used for body text, forms, and descriptions to maximize readability and maintain a clean modern look.

The combination creates a balance between sophistication and readability.

---

## Layout Technique Justification

The website uses a combination of **Flexbox** and **CSS Grid**, as each layout method is best suited for different parts of the interface.

### Flexbox

Flexbox is used for:

- Navigation bar
- Hero section
- Contact section
- Footer

These sections primarily require one-dimensional alignment (either horizontal or vertical). Flexbox simplifies spacing, alignment, and responsiveness while keeping the code concise.

### CSS Grid

The **Projects** section uses CSS Grid.

A three-column grid is created for larger screens, allowing projects to be displayed uniformly. At smaller screen sizes, media queries automatically convert the layout into a single-column arrangement, improving readability and usability on mobile devices.

### Responsive Design

The website contains two responsive breakpoints:

- **768px** – Tablet layout
- **480px** – Mobile layout

These breakpoints modify:
- Navigation layout
- Font sizes
- Hero section arrangement
- Project grid
- Contact form layout
- Footer alignment

This ensures the website remains usable across different screen sizes.

### CSS Variables

CSS custom properties (`:root`) are used to centralize the colour palette. This improves maintainability and allows future theme modifications by changing values in a single location.

---

## Features

- Semantic HTML5 structure (`header`, `nav`, `main`, `section`, `article`, `footer`)
- Responsive design using media queries
- Fixed navigation bar with smooth scrolling
- Flexbox and CSS Grid layouts
- Coffee-inspired colour palette
- Responsive project gallery
- Contact form with associated labels
- Hover and focus effects for better user interaction
- CSS transitions for smoother visual feedback
- Accessible image alt attributes
- External stylesheet without inline CSS

---

## Known Limitations

Although the website meets the assignment requirements, a few limitations remain:
- The contact form uses the `mailto:` protocol and therefore depends on the user's default email client instead of server-side processing.
- Images are stored locally, so the folder structure must be preserved when deploying the website.
- The website currently contains only basic CSS transitions and does not include JavaScript-based animations or dynamic interactions.
- Future versions may include additional sections such as Skills, Experience, Resume, Certifications, and a backend-powered contact form.

---

## Technologies Used

- HTML5
- CSS3
- CSS Flexbox
- CSS Grid
- Google Fonts
  - Cormorant Garamond
  - Manrope

---

## References

### Fonts

- https://fonts.google.com/specimen/Cormorant+Garamond
- https://fonts.google.com/specimen/Manrope

### Colour Palette Inspiration

- https://share.google/h8pUfQHdZJOxlUX2e

---

---

## AI Assistance Disclosure

This project was developed by me. However, **ChatGPT (OpenAI)** was used as an assistance tool for the following purposes:

- Writing and improving the majority of this README documentation.
- Reviewing, debugging, and identifying errors in the HTML and CSS code during development.
- Providing explanations of web development concepts and suggestions for code improvements.

All implementation decisions, design choices, code integration, testing, and final verification were completed by me.

---

## Author

**Dhruv S Nair**

Third-Year Computer Science and Engineering Student  
National Institute of Technology Warangal (NITW)