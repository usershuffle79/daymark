# Daymark
A free, dependency-free, installable countdown and count-up web app. All events are stored in your browser's local storage. No backend, API keys, accounts or subscriptions.

## Deploy on GitHub Pages
1. Create a GitHub repository (e.g. `daymark`). A public repository works with free GitHub Pages.
2. Unzip the download. Upload the **contents of the daymark folder**, not the folder itself, to the repository root on the main branch. Include all HTML, CSS, JS, manifest and PNG icon files. The hidden .nojekyll file is optional for this app.
3. From the repository, go to Settings → Pages → Build and deployment. Choose Deploy from a branch, then main and /(root), then Save.
4. Wait for deployment. GitHub displays the live URL in Settings → Pages, typically https://YOUR-USERNAME.github.io/daymark/.
5. Open it in Safari on iPhone → Share → Add to Home Screen, or use the equivalent browser install option on Android. After the first online visit, the app shell can run offline.

## Using the app
- Create unlimited events within the browser's storage quota, choose countdown or count-up, date, local time, optional note and color.
- Select any combination of years, months, weeks, days, hours, minutes and seconds. A single selected unit shows the total completed units; multiple selected units show a breakdown from largest to smallest. Years and months are whole calendar units, with month-end clamping; weeks/days are fixed 7×24/24 hours, so daylight-saving transitions can differ from calendar-day counts.
- Countdowns stop at zero on the target date; future count-ups wait at zero until their start.
- Pin, edit, delete, filter and sort events. Example events are optional.
- Settings offers dark/light/system display and JSON backups. Imports merge by event ID, updating matching events.
- Data does not automatically sync between devices/browsers or a new hosting URL. Private browsing, clearing site data or removing an installed web app may delete events. Back up periodically.
- The app recalculates from the stored event instant, not an incrementing timer. It doesn't provide background alarms or notifications.

## Updating
Upload changed files and commit to main. When modifying cached assets, bump the CACHE value in service-worker.js (e.g. daymark-v2) so the offline cache refreshes on the next online load.

## Local testing
Run `python -m http.server 8000` inside this folder then go to http://localhost:8000/.
