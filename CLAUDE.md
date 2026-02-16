# CLAUDE.md

## Project Overview

This is a **static HTML/CSS website** — a GitHub Pages starter template designed for learning Git and GitHub basics. It contains a single-page site with an Octocat image and welcome message.

## Repository Structure

```
hello-world/
├── index.html          # Main HTML page (entry point for GitHub Pages)
├── styles.css          # CSS stylesheet
├── images/
│   └── create-octocat.png  # Octocat image asset
└── README.md           # GitHub onboarding guide for beginners
```

## Tech Stack

- **HTML5** and **CSS3** — no frameworks, no JavaScript
- **No build system** — files are served as-is
- **No package manager** — no npm, no dependencies
- **No testing framework**
- **No linting or formatting tools configured**

## Development

This is a static site with no build step. To work on it:

1. Edit `index.html` for content changes
2. Edit `styles.css` for styling changes
3. Add images to the `images/` directory

The site is intended to be published via **GitHub Pages** by renaming the repository to `<username>.github.io`.

## Code Conventions

- HTML uses lowercase tags with standard HTML5 doctype
- CSS uses a universal reset (`* { margin:0; padding:0; }`)
- CSS selectors: IDs for unique elements (`#octocat`), element selectors for general styling (`p`)
- Font stack: Monaco, Courier New, DejaVu Sans Mono, Bitstream Vera Sans Mono, monospace
- Layout is centered with fixed-width blocks and auto margins

## Key Files

- **`index.html`** — The entire website. Contains the Octocat GIF (loaded from `octodex.github.com`) and a welcome paragraph. Line 15 is the main content area intended for user customization.
- **`styles.css`** — Global reset, image sizing (384px wide, centered), and paragraph styling (400px wide, 30px monospace font, centered).

## Git Info

- **Default branch**: `master`
- **Remote**: `origin`
