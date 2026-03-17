# HappyLand

Static, multi-page website for **HAPPY-LAND** (Hebrew, RTL) with shared styling and media assets.

## Project structure

- `pages/` - HTML pages (entry point: `homePage.html`)
- `css/` - shared and page-specific stylesheets
- `files/` - images and other static assets used by the pages
- `.vscode/` - editor settings (includes Live Server port configuration)

## Run locally

### VS Code Live Server (recommended)

1. Open the project folder in VS Code.
2. Install the extension **Live Server** (Ritwick Dey).
3. Open `pages/homePage.html`.
4. Choose **Open with Live Server**.

Note: this repo includes `.vscode/settings.json` with `liveServer.settings.port` set to `5501`.

## Pages

Main navigation links to:

- `DryInflatables.html`
- `WetInflatables.html`
- `SoapBubbles.html`
- `ForBabies.html`
- `Food.html`
- `About.html`
- `contact2.html`

## Deployment

This is a static site. You can deploy it to any static host (GitHub Pages, Netlify, etc.).

- Ensure the host serves the repository root (so `/pages/...` and `/css/...` paths resolve).
- If you use GitHub Pages, consider setting the site entry to `pages/homePage.html` (or move/duplicate it to `index.html` at the repo root).


