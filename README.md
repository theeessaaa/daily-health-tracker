# Daily Health Tracker

A personal health tracker that runs fully offline in the browser and installs to your home screen.

## Features
- **Water & drinks** — one-tap mug, 20 oz tumbler and glass buttons; daily fluid goal with a filling tumbler
- **Morning drinks** — tea, fruit juice, Mango Dragonfruit Lemonade, White Chocolate Mocha, Kape Kastila
- **Coffee check** — caffeine total vs. 400 mg, water reminder and a fact every time you log a caffeinated drink
- **Chips & sweets** — daily counters, weekly limits and monthly totals
- **Meals** — quick picks (bread & breakfast, fruits, meals, Din Tai Fung, fast food), calorie deficit target, healthy/unhealthy verdict
- **Fasting** — start/end timer, eating window, fasts per day/week/month
- **Dashboard** — daily score, day/week/month stats, junk food calendar, month-by-month comparison
- **Backup & restore** — export/import your data as JSON (Settings)

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Name, icon and colours for "Add to Home Screen" |
| `sw.js` | Service worker that caches the app for offline use |
| `icon-192.png`, `icon-512.png` | App icons |

## Data
Everything is saved in the browser's local storage on each device. Nothing is sent anywhere.
Use **Settings → Backup & restore** to move data between devices or keep a copy.

## Releasing an update
1. Change the app.
2. Bump the version in `index.html` (Settings card) and `VERSION` in `sw.js`.
3. Add a line to the changelog below.
4. Push to `dev`, test, then merge to `main`.
5. On the phone, open the app online once and reload — the new version is cached.

## Changelog
- **v1.0.0** — First release: drinks, coffee check, chips & sweets, meals, fasting, dashboard, backup & restore, offline support.
