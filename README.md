# HUMAN project page

Static project page for HUMAN (Unitree G1 multi-floor autonomy), Team Vector, CMU MRSD.

- `index.html` is the whole page; `fonts/` and `media/` hold everything it loads. No build step.
- `.nojekyll` tells GitHub Pages to serve the files as they are.
- Preview locally: `python3 -m http.server 8000` in this folder, then open http://localhost:8000.

## Launch (not yet: hold until the team says go)

1. Push this folder to `EigenVectorRobotics/human` (keep the repo private until launch).
2. On launch day: make the repo public, then Settings → Pages → Deploy from branch → `main`, folder `/ (root)`.
3. The page goes live at https://eigenvectorrobotics.github.io/human/ within a few minutes.

Source of truth while editing: the "HUMAN project page (edits)" artifact. Copy its index.html here before pushing.
