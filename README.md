[README.md](https://github.com/user-attachments/files/36468565/README.md)
# Kautilya Shukla | Portfolio (DevStudio)

A responsive, accessible single-page developer portfolio built with HTML, CSS and vanilla JavaScript for the **SkillMe Web Development Internship** project *"Modern Interactive Portfolio & DevStudio"*.

**Live site:** https://kautilyafsd15.github.io/kautilya-shukla-dev/
**Repository:** https://github.com/kautilyaFSD15/kautilya-shukla-dev

![Portfolio screenshot](images/screenshot.png)

## Features
**Week 1: HTML & CSS**
- Semantic layout (`header`, `nav`, `main`, `section`, `footer`), CSS variables, Flexbox/Grid
- Hero, about, skills, hobbies, three project cards and a certificate gallery with a CSS-only lightbox

**Week 2: Responsive layout & JavaScript**
- Mobile-first design, no horizontal scroll at 375px
- Hamburger menu (toggles an `open` class) that closes after a link is tapped
- Project cards rendered from a `projects` array with filter buttons

**Week 3: APIs & dark mode**
- Live "My GitHub Repos" section using `fetch` + `async/await`, with loading and error states
- Repos sorted by stars/recent updates, plus a language filter
- Dark mode toggle saved in `localStorage` (defaults to the visitor's system theme)

**Week 4: Contact form, accessibility & going live**
- Contact form with labels, `novalidate` + custom JavaScript validation (name required, valid email, message of at least 20 characters), inline error messages, success message and form reset
- Errors are announced to screen readers (`aria-live="polite"`, `aria-invalid`, `aria-describedby`)
- Skip-to-content link, visible focus ring on every interactive element, full keyboard navigation
- Improved colour contrast in light and dark themes, descriptive link names, meta description, theme-color and favicon
- Contact form connected to Formspree so messages reach my inbox (stretch goal)
- Deployed on GitHub Pages

## Accessibility
Checked with a Lighthouse audit in Chrome DevTools (Accessibility 90+) and by navigating the whole page with only the Tab and Enter keys.

## Tech
HTML5, CSS3 (variables, Flexbox, Grid, `:target` lightbox), JavaScript (DOM, events, `fetch`, `localStorage`, form validation)

## Deploy on Vercel
No build step is needed. Import the repo in Vercel, keep the Root Directory as `./`, Framework Preset `Other`, and leave Build Command and Output Directory empty (`vercel.json` already sets this).

## Run locally
Open `index.html` in a browser. File names are case-sensitive on GitHub Pages, so keep `images/` lowercase.

## What I learned
- Validating forms on the client and writing error messages that help the user
- Making a page usable by keyboard and screen readers (labels, focus styles, ARIA live regions, contrast)
- Auditing with Lighthouse and fixing what it reports
- Deploying a static site to GitHub Pages
