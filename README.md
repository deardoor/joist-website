# Joist Website

Static editorial landing page for [Joist](https://github.com/deardoor/joist), an open-source desktop workbench for Codex and Antigravity CLIs.

Designed and built with Joist by Xiaochunzi, the creator’s ChatGPT assistant.

## Files

- `index.html` — default English single-page static landing page at the site root, with accessible landmarks, anchor navigation, reciprocal `hreflang` links, and a static `EN / 中文` language switch.
- `zh/index.html` — Simplified Chinese (`lang="zh-CN"`) static landing page under `/zh/`, sharing the same stylesheet (`../styles.css`) and unmodified English product captures (`../assets/...`) with local `/zh/` anchor navigation and reciprocal `hreflang` links back to `../`.
- `styles.css` — dependency-free stylesheet using system-native serif, sans, and monospace stacks (including `:lang(zh-CN)` CJK font fallbacks and typography rules), warm architectural paper surfaces, charcoal ink, and selective timber accents from the Joist mark.
- `assets/joist-mark.svg` and `assets/joist.svg` — official Joist brand marks used for the transparent header/footer lockup and SVG favicon.
- `assets/media/` — privacy-reviewed English product captures recorded from this website project inside Joist, shared unchanged across both English and `/zh/` pages:
  - `hero-workspace.webp` — cropped screenshot of the Joist workspace showing the task session, applied DOM layout revision, and live site preview.
  - `worktree-review.webp` — cropped screenshot of genuine task edits and unified diff review in Joist before applying.
  - `dom-feedback.mp4` and `dom-feedback-poster.webp` — edited 10-second muted screen recording (with editorial cuts and static poster) showing DOM element selection and visual annotation on this site.
- `.nojekyll` — disables Jekyll processing for static GitHub Pages hosting.

## Local Preview

All asset and locale links use relative paths (`./assets/...`, `./styles.css`, `./zh/` from the root; `../assets/...`, `../styles.css`, `../` from `/zh/`) with zero external dependencies and no JavaScript redirects, so both locales work at a custom domain root or under a GitHub Pages project subpath.

Serve the repository root with any static HTTP server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/` (English default) and `http://localhost:8080/zh/` (Simplified Chinese).

To verify GitHub Pages subpath compatibility locally, serve from a parent directory so the site is mounted under a subpath (for example, `http://localhost:8080/<repo-name>/` and `http://localhost:8080/<repo-name>/zh/`) and confirm all styles, icons, language switches, screenshots, and video resolve cleanly.
