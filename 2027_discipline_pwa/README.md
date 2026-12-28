# 2027 — Year of Discipline (PWA)

This folder is the installable Progressive Web App version of your existing tracker.

## What's included
- `index.html`: your existing tracker, adapted for PWA installation
- `manifest.webmanifest`: app name, theme, display mode, and icons
- `service-worker.js`: caches the app shell for offline loading
- `icons/`: app icons

## Important
A PWA must be served from **HTTPS** (or localhost during development). Opening `index.html` directly as a local file will not enable installation or service workers.

Your existing tracker still stores its data in this browser's local storage. This package does **not** add cloud sync. Export a JSON backup regularly, especially before changing browsers or devices.

## Deploy
Upload the *contents* of this folder to an HTTPS static host such as GitHub Pages or Netlify. Once deployed, open the HTTPS URL in Chrome on Android and choose **Install app** (or ⋮ > Add to Home screen).

## Updating
When you change the app, update the cache name in `service-worker.js` (for example `discipline-2027-v2`) so installed devices fetch the new app shell.
