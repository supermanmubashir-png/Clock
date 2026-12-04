# Clock

A lightweight, installable Clock PWA built with vanilla HTML, CSS and JavaScript.

## Features

- Live digital clock and date
- Alarms with labels, repeat days, enable/disable and delete
- World clock with selectable cities and time zones
- Countdown timer with presets
- Stopwatch with lap tracking
- Light/dark themes, accent colours and 12/24-hour time
- Local settings storage
- PWA manifest and offline service worker

## Files

- `index.html` — app interface and functionality
- `manifest.json` — install metadata
- `sw.js` — offline caching
- `icon.png` — optional app icon asset referenced by the manifest and HTML; add your own 192×192 or 512×512 PNG

## Important alarm limitation

Web PWAs cannot guarantee an alarm will sound when the browser is fully closed, the operating system suspends the app, or the device is asleep. Alarm checks and audio run while the app is active. Notification support and delivery depend on browser and operating-system permissions.

## Install

Open the deployed site in a supported browser and use its **Install app** or **Add to Home Screen** option. Serve the site over HTTPS for service workers and PWA installation.

## Privacy

Alarm settings and preferences are stored locally in the browser using local storage. No account or external service is required.