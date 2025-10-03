
# Epic Golf Club Sans – Beefree custom font package

This package is ready to host on **GitHub Pages** so you can paste a single CSS URL into Beefree.

**Final CSS URL (paste this into Beefree):**
https://paytonelliott.github.io/fonts/epic-golf-club-sans.css

## How to deploy with GitHub Pages

1. Create a public repo named `fonts` under your GitHub account **Paytonelliott** (or use the one you provided).
2. Download and unzip this package. Add/commit the files to the root of the repo.
   - `epic-golf-club-sans.css`
   - `EGC-SansRegular.ttf`
   - `EGC-SansMedium.ttf`
   - `.nojekyll`
3. Enable **GitHub Pages**:
   - Go to *Settings → Pages*.
   - **Source**: `Deploy from a branch`.
   - **Branch**: `main` (or `master`), folder `/ (root)`.
   - Save.
4. After Pages deploys, your files will be live at:
   - https://paytonelliott.github.io/fonts/epic-golf-club-sans.css
   - https://paytonelliott.github.io/fonts/EGC-SansRegular.ttf
   - https://paytonelliott.github.io/fonts/EGC-SansMedium.ttf

## About WOFF2/WOFF (optional)
Add `EGC-Sans-Regular.woff2` / `.woff` and `EGC-Sans-Medium.woff2` / `.woff` here later; the CSS already references them (they're listed first). If not present, browsers will fall back to the `.ttf` lines.

## Using in Beefree
In **Settings → Custom Fonts**, paste:
https://paytonelliott.github.io/fonts/epic-golf-club-sans.css

Then use:
```css
font-family: "Epic Golf Club Sans", Arial, sans-serif;
```

## CORS
GitHub Pages serves fonts fine cross-origin; no special headers needed.
