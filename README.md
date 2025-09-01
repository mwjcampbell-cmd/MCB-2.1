# Matty Campbell Building — Full PWA

This is the full, installable PWA version of your original single-file app — now with IndexedDB, offline support, and a mobile-friendly bottom navigation bar.

## Features
- All original sections: Home, Work Log, Job Sites, Tasks, Calendar, Materials, Cutting List, Reports, Settings
- IndexedDB persistence for all data sets
- Edit/Update flows with Cancel for Work Logs, Sites, Events, Materials, Tasks, Cutting List
- Delete confirmations
- Installable (manifest + service worker)
- Offline fallback page

## Deploy on GitHub Pages
1. Upload this folder to a repo (e.g. `mcb-pwa`).
2. In repo settings, enable **Pages** (from main branch, `/root`).
3. Open your Pages URL on a phone and **Add to Home Screen** / **Install**.

## Notes
- This PWA stores data locally on the device (IndexedDB). No GitHub-side storage.
- Clearing browser data will remove your entries.
