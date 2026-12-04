# Goal Tracker

Single-file offline-first goal tracker. The main application is `index.html`;
there is no build step and no runtime package dependency.

## Local preview

- Canonical local preview port: **8000** on localhost.
- Start from this directory with:
  ```bash
  python3 -m http.server 8000
  ```
- Preview URL: http://localhost:8000/
- Do not use the Devin browser-preview proxy for this project. Start the
  server and give the user the direct localhost URL to open in their browser.
- Before starting a server, check whether port 8000 is already in use. Do not
  start a duplicate server or choose another port unless the user asks.

## Environment and verification

- Do not install packages globally. The app does not need dependencies for
  normal development.
- Validate embedded JavaScript syntax after changing `index.html`. Temporary
  validation tools, if needed, must stay in `/tmp` or another approved isolated
  location.
- When changing app assets or `index.html`, bump the service-worker cache name
  in `sw.js` so installed/PWA clients pick up the new version.

## Data and sync

- Tracker data is stored in browser localStorage under `goal-tracker-v1`.
- Export/import and Supabase cloud sync serialize the whole state object, so
  new persisted state arrays must be initialized for older backups/imported
  data.
- Never put Supabase secret/service-role keys in this repository; the existing
  publishable key is client-safe.
