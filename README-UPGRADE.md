# MindShift 360 v2 — Upgrade instructions

1. On your EXISTING iPhone app, open Home > Export backup. Save the JSON in Files/iCloud Drive. Do not delete your Home Screen app or clear website data.
2. In the same existing GitHub repository (`Mindshift360`), upload the CONTENTS of this folder at the repository root. Overwrite `index.html`, `app.js`, `style.css`, and `sw.js` (plus other included files if asked). Do not create a second nested folder or change the URL.
3. Commit changes. GitHub Pages will redeploy. Reopen the installed app, close and reopen if needed; refresh Safari page if it seems cached.
4. Check existing journal, goals, photos, and challenge progress BEFORE entering new data.
5. Settings > Export full backup (v2) backs up both original data and new preferences. Keep this file private.

## Features and limitations
- Guided audio uses built-in speechSynthesis; voices vary and playback requires a tap. No copyrighted recordings.
- Morning/evening reminders are in-app check-ins and time settings. They are NOT iOS background push notifications; configure alarms in iPhone Clock separately if needed. Web Push requires a server or push provider and user permission.
- The coach is a transparent, offline rule-based assistant, not a generative AI model. No API keys, payments, or server.
- Money lessons are educational, not investment advice or promises of wealth.
- Theme preferences and coaching history are stored in a new localStorage key; original data stays in `mindshift360-v1`.
- Data does not automatically sync between devices. Back up before clearing Safari data, deleting the installed app, or changing devices.
- App is provided as source files; test on your iPhone after deployment.
