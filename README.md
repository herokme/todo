# Today

A personal, phone-first to-do PWA. One screen for today: a momentum score and streak up top, a small capped "Do Today" list, habit streaks, and a "Someday" drawer. Unfinished tasks roll once, then retire to Someday — no backlog, no guilt.

All data lives in your browser's localStorage on your own device. Nothing is uploaded anywhere.

## Install on iPhone

1. Open the GitHub Pages URL in Safari.
2. Tap Share → **Add to Home Screen**.
3. Launch it from the home-screen icon — it runs full-screen and works offline.

## Tech

Single self-contained `index.html` (inline CSS + JS), a PWA `manifest.json`, and a `sw.js` service worker for offline caching. No build step, no backend.
