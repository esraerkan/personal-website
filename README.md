# Esra Erkan — Personal Website

A single-page personal/portfolio website for Esra Erkan, a Data Analytics Professional. Built as a static site with plain HTML, CSS, and JavaScript — no build step, no dependencies.

## Structure

```
.
├── index.html              # All page content (hero, about, experience, skills, education, contact)
├── styles.css              # All styling (custom CSS, no framework)
├── script.js               # Footer year + scroll-reveal IntersectionObserver
├── esra.png / esra.jpeg    # Hero photo assets
└── Esra Erkan Resume.pdf   # Resume (not currently linked from the page)
```

## Running locally

Because it's a static site, you can either open `index.html` directly in a browser, or serve the folder with any static file server. A server is recommended so relative asset paths and fonts behave consistently.

```bash
# Python
python3 -m http.server 8000

# Node
npx serve .
```

Then open http://localhost:8000.

## Editing

- **Content** (text, experience entries, contact details): edit `index.html` directly.
- **Styling** (colors, layout, typography): edit `styles.css`. Fonts come from Google Fonts (Fraunces + Inter).
- **Behavior** (scroll-reveal animations): edit `script.js`.

There is no build, bundler, or package manager — changes are live on refresh.

## Deployment

Any static host works (GitHub Pages, Netlify, Vercel, Cloudflare Pages, S3). Just upload the repo contents; no build command needed.
