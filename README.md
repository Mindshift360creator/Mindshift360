# MindShift 360 — iPhone/iPad/Windows PWA

This is a complete static Progressive Web App (HTML/CSS/JavaScript) with 21 original daily exercises, goal tracking, journal, photo vision board, progress dashboard, local storage, and JSON export/import. No account, subscription, or paid program required. Not affiliated with Kamily Krebs or a PRISM-branded course. This is a self-reflection tool, not medical care or a promise of financial results.

## Publish for free using Windows and GitHub Pages

1. Unzip `MindShift360-PWA.zip` on your Windows computer.
2. Sign in to https://github.com and create a new **public** repository (for example `mindshift360`). GitHub Pages on GitHub Free typically requires a public repository. **Do not upload journal entries, backup JSON files, or private photos** to this repository.
3. Open the repository's **Add file → Upload files**, upload the **contents** of the extracted `MindShift360-PWA` folder (index.html, app.js, style.css, etc.) to the repository root, then commit.
4. In the repository go to **Settings → Pages → Build and deployment**, select **Deploy from a branch**, branch **main**, folder **/(root)**, then Save.
5. Wait for GitHub Pages to publish; your address will look like `https://YOUR-USERNAME.github.io/mindshift360/`. Open it to check the app. GitHub Pages serves HTTPS.
6. On iPhone/iPad open the published URL in **Safari**. Tap **Share → Add to Home Screen → Add** (on some iOS versions, choose **Open as Web App** if offered).
7. Launch MindShift 360 from the new Home Screen icon. After the first successful load, previously cached app assets should be available offline.

## Privacy, limitations and backups

- Your personal entries and vision photos are saved only in that browser's localStorage on that device. They are not uploaded to GitHub or the server by this app.
- There is **no account, encryption, passcode, automatic backup, or cross-device sync**. Data in Safari and the installed Home Screen app may not be shared. Treat each installation as separate; use Export/Import backup to transfer data.
- Clearing site data, changing browsers, reinstalling, or device failure may remove entries. Export a backup regularly using Home → Export backup, and store it securely. Imports replace current entries.
- The photo board resizes images and browser storage is limited; export backups and keep the board small.
- GitHub Pages is public hosting for the app's **code**, not your private entries. Do not put private content in the source folder.
- If updating app code, the service worker may keep older files cached until the cache name in `sw.js` is changed. This release uses `mindshift360-static-v1`.
- Requires a modern browser with localStorage, service workers, and canvas support. PWA installation behavior varies by iOS version.
- This is a source package, not a native iOS binary or App Store app. It has not been tested on physical Apple devices.

## Run locally on Windows for a preview

From the unzipped folder, if Python is installed, run `python -m http.server 8000` then open `http://localhost:8000`. Service worker installation requires HTTPS or localhost; simply opening index.html as a file is not the recommended test.
