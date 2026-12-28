# NYRA machines® Sheet — AI Spreadsheet PWA

A free, browser-based AI spreadsheet workspace with live chat commands, formulas (`SUM`, `AVG`, `IF`, `XLOOKUP`), formatting, charts, multi-sheet support, undo history, and CSV/JSON import-export.

Uses **BYOK (Bring Your Own Key)**: each user enters their own Groq API key (`gsk_...`) locally in **Config** (`localStorage`).

> **Note on `.zip` downloads:** Downloading the repository `.zip` does **not** auto-install the app or create a home-screen shortcut on its own. For the zero-setup experience, open the hosted **GitHub Pages** URL.

## Install / Add to Home Screen
- **Android / Chrome / Edge (HTTPS):** Open the GitHub Pages app and click **Install** (or use the browser menu to install as an app).
- **iPhone / iPad (Safari):** Open the GitHub Pages app, tap **Share → Add to Home Screen**.
- **Desktop shortcut helper:** Use **Shortcut** in the toolbar to download a `.url` file pointing to the hosted app.

## Local Preview (From `.zip`)
1. Extract the files (`index.html`, `manifest.json`, `sw.js`, `nyra-ds.jpg`, `icon-192.png`, `icon-512.png`).
2. Serve the folder over HTTP/HTTPS (for example with a local static server) instead of opening `index.html` via `file://`, so Service Workers and install prompts work properly.
3. If you updated `sw.js` or `index.html` and still see an older build, do a hard refresh or unregister the old Service Worker in DevTools.

## Privacy & Limits
- API keys stay in browser `localStorage` and are never hardcoded in the repository.
- Sheet context is sent to Groq to execute commands—avoid using sensitive or confidential data.
- Best suited for small-to-medium sheets; for heavy `.xlsx`/VBA workflows, use desktop Excel.
