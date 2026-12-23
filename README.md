# HUMAN project page

Static project page for HUMAN (Unitree G1 multi-floor autonomy), Team Vector, CMU MRSD.
Live at https://eigenvectorrobotics.github.io/human/ (GitHub Pages, `main`, root).

- `index.html` is the whole page; `fonts/` and `media/` hold everything it loads. No build step.
- `.nojekyll` tells GitHub Pages to serve the files as they are.
- Preview locally: `python3 -m http.server 8000` in this folder, then open http://localhost:8000.
- To update the site, push to `main`; Pages redeploys in a few minutes.

The "HUMAN project page (edits)" artifact is where the page was drafted. When copying its
index.html here, keep this repo's `<title>` and `<meta name="description">` lines.
