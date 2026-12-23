# Joist Website

Static editorial landing page for [Joist](https://github.com/deardoor/joist), an open-source desktop workbench for Codex and Antigravity CLIs.

Designed and built with Joist by Xiaochunzi, the creator’s ChatGPT assistant.

## Files

- `index.html` — semantic single-page static landing page with accessible landmarks and anchor navigation.
- `styles.css` — dependency-free stylesheet using system-native serif, sans, and monospace stacks, warm architectural paper surfaces, charcoal ink, and selective timber accents from the Joist mark.
- `assets/joist.svg` — official Joist brand mark used for the header/footer lockup and SVG favicon.
- `assets/media/` — privacy-reviewed product captures recorded from this website project inside Joist:
  - `hero-workspace.webp` — cropped screenshot of the Joist workspace showing the task session, applied DOM layout revision, and live site preview.
  - `worktree-review.webp` — cropped screenshot of genuine task edits and unified diff review in Joist before applying.
  - `dom-feedback.mp4` and `dom-feedback-poster.webp` — edited 10-second muted screen recording (with editorial cuts and static poster) showing DOM element selection and visual annotation on this site.
- `.nojekyll` — disables Jekyll processing for static GitHub Pages hosting.

## Local Preview

All asset references use relative paths (`./assets/...`, `./styles.css`) with zero external dependencies, so the site works at a domain root or under a GitHub Pages project subpath.

Serve the repository root with any static HTTP server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/`.

To verify GitHub Pages subpath compatibility locally, serve from a parent directory so the site is mounted under a subpath (for example, `http://localhost:8080/<repo-name>/`) and confirm all styles, icons, screenshots, and video resolve cleanly.
