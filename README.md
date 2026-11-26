# TRIPLO — Luxury Travel Planner

A phone-first, static travel planner built with HTML, CSS and vanilla JavaScript. Data is stored in the current browser with LocalStorage. No backend or account is required.

## Project structure

```text
TRIPLO/
├── index.html
├── dashboard.html
├── trips.html
├── itinerary.html
├── budget.html
├── packing.html
├── explore.html
├── journal.html
├── settings.html
├── css/
│   └── style.css
├── js/
│   ├── main.js
│   ├── trips.js
│   ├── budget.js
│   ├── packing.js
│   ├── itinerary.js
│   └── data.js
├── assets/
│   ├── logo.png
│   ├── bg-marble.jpg
│   └── plane-trail.jpg
├── manifest.json
├── service-worker.js
└── README.md
```

## Open on Android with Acode

1. Download `TRIPLO.zip` to your phone.
2. Open your Files app or ZArchiver, find the ZIP, and choose **Extract**.
3. Open Acode → Open Folder → select the extracted `TRIPLO` folder.
4. Open `index.html`. Use Acode Preview if available. For full PWA/service-worker testing, use a hosted HTTPS URL (Netlify or GitHub Pages); service workers do not run from `file://`.
5. Keep the folder structure unchanged. Do not move HTML files away from the `css`, `js` and `assets` folders.

## Upload to GitHub from your phone

1. Sign in or create an account at https://github.com.
2. Tap **+** → **New repository**. Name it `triplo`, choose Public or Private, then Create repository.
3. In the new repository choose **Add file → Upload files**.
4. Upload the contents *inside* the extracted `TRIPLO` folder (the nine HTML files, folders, manifest, service worker and README). Ensure `index.html` is at the repository root, not inside another nested TRIPLO folder.
5. Commit the upload.

## Deploy on Netlify from your phone

1. Sign in at https://app.netlify.com using your GitHub account.
2. Choose **Add new project → Import an existing project**.
3. Select GitHub, authorise if asked, then choose the `triplo` repository.
4. For a plain static site leave Build command blank and Publish directory as `.` (or the repository root), then deploy.
5. When deployment finishes, open the generated `https://...netlify.app` address. In Chrome, open the menu and choose **Add to Home screen** or **Install app** if offered.

## Important notes

- **Offline:** After the first successful visit online, the service worker caches the core app files. Your saved data remains in LocalStorage on that browser/device. The first load and remote destination photos/Google Fonts require internet.
- **Images:** The uploaded globe-and-airplanes image is used as the logo; the uploaded marble image is used as the background. A third uploaded brown plane-trail image is kept in assets as an extra brand mood image.
- **Currency:** Demo conversion rates are stored in `js/data.js`. They are illustrative, not live market rates. Update them before relying on conversions.
- **Travel estimates and emergencies:** Destination costs are rough planning estimates. Emergency numbers and embassy contacts must be checked with official local sources and entered by the user; the app does not provide live government or emergency data.
- **Photos:** Journal photo URLs are saved locally as text links. Use public image URLs; browser LocalStorage is not designed to store large photo files.
- **Data safety:** LocalStorage is tied to the browser and device. Clearing browser storage can erase your trips, expenses and memories. Download a backup from Settings periodically.
- **Privacy:** No data is sent to a server by this app. External image URLs, Google Fonts and links will contact their respective providers when loaded.
