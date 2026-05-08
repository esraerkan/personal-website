# CLAUDE.md

Guidance for Claude Code (and other agents) working in this repo.

## What this is

A static, single-page personal website for Esra Erkan (data analytics professional). Three source files, no build step, no dependencies, no package manager.

- `index.html` — all markup and copy. Sections: nav, hero, about, experience (timeline), skills, education, contact, footer.
- `styles.css` — all styling. Plain CSS, custom properties, no framework. Fonts: Google Fonts (Fraunces, Inter).
- `script.js` — two tiny behaviors: sets the footer year, and adds a `.in` class to elements with `.reveal` as they scroll into view (IntersectionObserver).
- `esra.png`, `esra.jpeg` — hero photo (the page uses `esra.png`).
- `Esra Erkan Resume.pdf` — resume file, present in repo but not linked from the page.

## Running / previewing

There is no build. Serve the directory statically:

```bash
python3 -m http.server 8000
# or: npx serve .
```

Open http://localhost:8000. Refresh to see changes — there is no HMR.

For UI/visual changes, actually open the page in a browser and verify the result; there are no tests or type checks to lean on.

## Conventions to preserve

- **No build tooling.** Don't add npm/yarn, bundlers, frameworks, or transpilation unless the user explicitly asks. The "static, zero-dependency" property is a feature.
- **Single HTML file.** Don't split sections into separate files or templating systems.
- **Section structure in `index.html`:** each major section uses `<section class="section">` (or `section-soft` for alternating backgrounds) wrapping a `.container`, with a `.section-label` eyebrow and an `<h2>`. Match this when adding sections.
- **Scroll-reveal:** `script.js` auto-attaches `.reveal` to `.section, .t-item, .skill-card, .edu-card, .contact-card`. New element types that should animate in either need to be added to that selector list or given the `reveal` class manually.
- **IDs as anchor targets:** the nav links to `#about`, `#experience`, `#skills`, `#education`, `#contact`. Keep these IDs stable.
- **Assets are referenced with relative paths** (e.g. `src="esra.png"`). Keep them at the repo root.

## Common tasks

- **Update copy / experience / contact info:** edit `index.html` directly.
- **Tweak colors / spacing / typography:** edit `styles.css`. Look for CSS custom properties at the top of the file.
- **Add a new section:** mirror the existing `<section>` pattern, give it an `id`, and add a matching nav link in the header.
- **Swap the hero photo:** replace `esra.png` (or update the `<img src>` in `index.html`).

## Deployment

Any static host (GitHub Pages, Netlify, Vercel, Cloudflare Pages). No build command. The `main` branch is the deploy source.

## Things to avoid

- Don't introduce a framework "for future flexibility."
- Don't inline large base64 assets into HTML/CSS — keep images as separate files.
- Don't commit secrets; this is a public-style static site with no backend.
- Don't rename anchor IDs without also updating the nav links.
