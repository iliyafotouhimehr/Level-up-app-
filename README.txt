LEVEL UP — Installable Offline PWA

CONTENTS
- index.html: app interface
- app.js: missions, restrictions, wallet, shop, statistics and local data
- manifest.webmanifest: install metadata and app icon
- sw.js: offline cache
- icons/: app icons

IMPORTANT
A Progressive Web App must be served from HTTPS (or localhost) for installation and service workers.
Opening index.html directly from the file manager will not enable install/offline caching.

QUICK DEPLOY (GitHub Pages)
1. Create/sign in to GitHub and create a new public repository.
2. Upload all files and folders from this package to the repository root.
3. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
4. Wait for the Pages URL to become available.
5. Open that HTTPS URL in Chrome on Android, allow it to load once online, then choose Install app / Add to Home screen.
6. Open it once while online so its files are cached. Then it can work offline.

DATA
Your app data is saved in this browser/device using localStorage. Use Export backup regularly.
Clearing browser site data, uninstalling/resetting the browser, or switching devices may remove local data. Exported JSON backups can be kept safely; import is not included in this first version.

RULES
Study: >=9 hours = 20 coins; 7 to under 9 = 10; under 7 = 0.
Other missions: configured coin reward when checked.
Daily completion bonus: +50 coins when all missions are complete and no violations were logged.
Weekly bonus: +300 coins at each 7-day successful streak milestone.
Each violation deducts its individually configured penalty.
A successful day requires all current missions complete and no logged violations.

The app does not sync across devices and has no account/cloud backend in this version.
