# Project 1 — Phone Web Preview

This repository hosts a browser-based preview of the phone interface from the Ren'Py visual novel project.

## Open locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
The workflow in `.github/workflows/pages.yml` publishes the static site. In repository Settings → Pages, choose **GitHub Actions** as the source if Pages is not enabled yet.

## Included in the preview
- The original transparent PNG app-icon artwork from the Project 1 archive, embedded into the page so it displays without colored square backgrounds.
- Responsive phone home screen.
- VK-style local feed, search, chats and light/dark theme switch.
- Notes with browser-local saving.
- Gallery image picker (select photos from the device).
- Contact list and simulated call screen.

## Important limitation
This is a standalone HTML prototype, not a conversion of the full Ren'Py game. Story scenes, original Ren'Py transitions, game audio, and the complete project assets are not included. Notes and feed posts are stored in the current browser using local storage. Gallery images are selected manually and are not uploaded to the repository.
