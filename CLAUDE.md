# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Project Overview

This is a static GitHub Pages website — a beginner-friendly starter project with no build system, no dependencies, and no frameworks. It serves as a personal landing page deployed via GitHub Pages.

## Repository Structure

```
hello-world/
├── index.html          # Main HTML page (entry point, rendered by GitHub Pages)
├── styles.css          # CSS stylesheet
├── images/             # Static image assets
│   └── create-octocat.png
├── README.md           # Educational guide for new GitHub users
└── CLAUDE.md           # This file
```

## Tech Stack

- **HTML5** — page structure (`index.html`)
- **CSS3** — styling (`styles.css`)
- **No JavaScript, no build tools, no package manager**

## Development

There is no build step, test suite, or linting configuration. The site is pure static HTML/CSS.

To preview locally, open `index.html` in a browser. No server is required.

## Deployment

The site deploys automatically via **GitHub Pages** when changes are pushed. The `index.html` file in the repository root is served as the home page.

## Code Conventions

- **HTML**: Standard HTML5 doctype. External stylesheet linked in `<head>`. Keep markup simple and flat.
- **CSS**: Universal reset (`* { margin:0; padding:0; }`). Use `display: block` with `margin: auto` for centering. Font stack: Monaco, Courier New, monospace fallbacks.
- **Images**: Stored in the `images/` directory. External images (e.g., from Octodex) are referenced via CDN URL in `<img>` tags.

## Key Files

| File | Purpose |
|------|---------|
| `index.html` | The rendered website — edit this to change page content |
| `styles.css` | All visual styling — edit this to change appearance |
| `README.md` | Educational documentation for GitHub beginners (not rendered on the site) |
