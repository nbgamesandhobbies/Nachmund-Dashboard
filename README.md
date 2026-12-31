# The Nachmund Gauntlet — Campaign Dashboard (v3 Ready-to-Upload Package)

This package includes both logos already cropped and placed in `assets/` so you can drag-and-drop straight into GitHub.

## Files Included
- `index.html` — Dark-mode dashboard with Warhammer 40,000 `loading....` overlay and North Bay Games & Hobbies top banner logo.
- `assets/warhammer-logo.jpg` — Warhammer 40,000 logo for the loading overlay.
- `assets/nb-games-logo.jpg` — North Bay Games & Hobbies logo for the top banner.
- `Code.gs` — Google Apps Script JSON endpoint (paste into Google Sheets > Extensions > Apps Script; do not rely on it inside GitHub Pages).

## Upload Steps
1. Paste your Google Apps Script Web App URL into `const LIVE_API_URL = "";` inside `index.html`.
2. Upload `index.html` and the `assets/` folder to the root of your `Nachmund-Dashboard` GitHub repository.
3. Commit to `main` and confirm GitHub Pages is serving `main` / `/ (root)`.
