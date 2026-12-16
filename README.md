# Project 1 — Phone Web Preview

This repository currently hosts a **browser-based preview of the phone interface** from the Ren'Py visual novel project.

## Open locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
A Pages workflow is included in `.github/workflows/pages.yml`. In the repository settings, choose **Pages → Build and deployment → Source: GitHub Actions** if Pages is not already enabled. The workflow will publish the site after the next push to `main`.

## What this preview includes
- Responsive phone home screen with vector icons (transparent by design; no square PNG backgrounds).
- VK-style local feed, search, chats and light/dark theme switch.
- Notes with browser-local saving.
- Gallery image picker (select photos from the device).
- Contact list and simulated call screen.

## Important limitation
This is a **standalone HTML prototype**, not a conversion of the full Ren'Py game. Story scenes, original Ren'Py transitions, game audio, and the complete project assets are not included. Notes and feed posts are stored in the current browser using local storage. Gallery images are selected manually and are not uploaded to the repository.
