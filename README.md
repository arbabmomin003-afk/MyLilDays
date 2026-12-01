# LittleDays 1.0
A little more peace. An original, mobile-first, single-baby care journal with no account, analytics, external fonts, API fees or dependencies.

## Try it on your phone
1. Extract the ZIP. Create a GitHub repository (for example, `littledays`).
2. Upload the contents of this folder at the repository root; `index.html`, `app.js`, `core.mjs`, `style.css`, the manifest, service worker and icons must remain together. Do not upload personal backups.
3. In repository Settings → Pages, select Deploy from a branch, `main`, `/(root)`; save. Open the HTTPS URL GitHub provides.
4. In iPhone Safari use Share → Add to Home Screen; in Android Chrome use Install app / Add to Home screen when available. The exact browser menu varies by device.
5. Create your baby's profile, or select sample data. Sample data is fictional; use Start fresh to remove it before entering real records.

The public GitHub Pages URL is accessible to anyone. Records are stored locally on the individual browser/device, not in the repository. This is not a native iOS/Android app. Do not use a `file://` link as a substitute for HTTPS hosting. For local development, serve the directory with `python3 -m http.server 5173` and open http://localhost:5173 on the same computer.

## Features
- Today: bottle volume, feeding counts, nursing minutes, logged sleep, diaper totals, last logged care, quick entry and timeline.
- Feeding: formula, expressed breast milk, breastfeeding side, solids. Nursing timer. Pumping has its own timer and optional milk volume.
- Sleep: nap/night sleep manual entries or running timer. Completed sleep crossing midnight is divided between calendar days; overlaps are merged for daily totals. Active timers are not included in totals until finished.
- Diapers: wet, dirty, mixed and dry. A mixed diaper is one change and appears in both wet and dirty counts.
- History: date navigation, filters, editing and deletion. Profile: growth, health notes, medication already administered, vaccination appointments and records, milestones, expenses and notes.
- Insights: 7/30-day charts, growth measurements and expenses. Missing logged days count as zero; the interface indicates coverage. No medical standards or interpretations.
- Caregiver handover and printable 7/30-day care reports, text sharing/download, CSV export and JSON backup/restore.
- Light, dark and system appearance; responsive navigation and offline app-shell service worker.

## Privacy & safety
This version stores a single baby's records in localStorage. The files do not contain your baby's data. Storage is not encrypted, there is no password or cross-device sync, and browser storage can be cleared/evicted. Avoid entering real records on shared devices. Back up regularly and store exported files privately. The app warns when persistence fails. It is not a medical monitor, and it does not diagnose, recommend doses, set feeding/sleep targets or notify you of urgent issues. Confirm care details directly with caregivers and professionals. Vaccination appointments are recorded, not scheduled as OS notifications. Sharing is initiated by you. Print/save PDF relies on the device's browser print functionality.

## Verification
`node --test core.test.mjs` (Node 18+) runs the included 10 calculation/validation tests. Browser UI interactions were exercised using embedded Chromium with simulated localStorage because normal URL navigation was blocked by the test environment. Verified entry, timer state persistence to storage, handover, deletion, chart rendering, theme, backup/restore and Today page widths of 320/375/430px. Actual HTTPS deployment, service worker offline installation, real device storage/printing/share, VoiceOver/TalkBack, and Etsy delivery still need real-device testing.

## Source files
`index.html` entry point; `style.css` theme and UI; `app.js` screens and interaction; `core.mjs` data and calculations; `core.test.mjs` tests; `manifest.webmanifest` install metadata; `sw.js` offline shell; `logo.svg` and PNG icons. No build required. Change the service worker cache version when updating the app. App data is separate from the shell cache.
