# Umpire website

Static marketing site for Umpire, a DRS (decision review) app for local cricket leagues.
Hosted on GitHub Pages with a custom GoDaddy domain.

- Plain HTML/CSS: `index.html`, `styles.css`. No build step.
- Colors are the `:root` variables at the top of `styles.css`. They come from the apps:
  forest green `#245B43` (apps/Umpire-camera) and the analysis colors from the 3D LBW view.
- `assets/`: real app screenshots (status bars cropped off) and the three camera-angle frames.
- Download buttons: `data-app="ios"` links to the TestFlight public link, `data-app="android"` to the Play testing opt-in link (hero and download sections). Update both places if the links change.
- Keep `.nojekyll` and `CNAME` at the repo root. Don't delete them.
- Preview locally: `python3 -m http.server 8000`
