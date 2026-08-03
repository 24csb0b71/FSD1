# Siddanth Sarath — Portfolio Website

## About
A simple, responsive portfolio website built to showcase my projects, technical skills, and academic background at NIT Warangal. 

## Design Rationale
I wanted a clean, uncluttered layout with a classic computer science portfolio aesthetic—dark navy accents paired with neutral backgrounds for good contrast. The typography uses Poppins across all sections to keep the hierarchy consistent and readable. Instead of adding heavy decorative graphics, the design relies on structured cards and simple hover states to keep the focus entirely on content.

## Layout Technique Justification
* **CSS Grid:** Used for the Skills and Projects sections (`repeat(auto-fit, minmax(...))`). This allows the cards to wrap cleanly onto new lines depending on screen width, making the grid naturally responsive across mobile and desktop.
* **Flexbox:** Used for one-dimensional layouts like the navigation bar header, hero button group, and footer links where item alignment and equal spacing are critical.
* **Semantic Markup:** Built using native HTML5 structural tags (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`) rather than plain `<div>` containers. This improves browser readability and accessibility.

## Known Limitations
* **Static Contact Form:** The contact form currently lacks backend functionality (like PHP, Node.js, or an API like Formspree), so submitting it doesn't actually dispatch an email yet.
* **Hardcoded Content:** Project details and skill lists are written directly in HTML. Connecting a simple JSON file or API to render them dynamically would make updates easier in the future.