# HIMAN All-in-One Tools

A lightweight browser-based productivity app built with plain HTML, CSS and JavaScript. No Python, Node.js, framework, or package installation is needed.

## Features
- Overview dashboard and live clock
- Task manager (saved in browser local storage)
- Quick notes (saved in browser local storage)
- Calculator
- Text tools: uppercase, lowercase, title case, clean spaces, word/character count
- Password generator using the browser crypto API
- Focus timer
- Unit converter

## Run locally
1. Extract this ZIP.
2. Open the `HIMAN-All-in-One-Tools` folder.
3. Double-click `index.html`.
4. It opens in your browser. No installation is needed.

Some browser features (such as clipboard access and installable PWA support) work best when hosted on HTTPS.

## Make it a Windows-style app without installing a runtime
1. Create a free GitHub account and a new **public** repository, for example `himan-tools`.
2. Upload `index.html`, `manifest.json`, and `sw.js` to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Under Build and deployment choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Open the Pages URL in Microsoft Edge.
6. In Edge, open **… → Apps → Install this site as an app** (if offered).
7. Pin the installed app to Start or taskbar.

This is a Progressive Web App (PWA), not a native `.exe`. It runs in an Edge app window and does not require Python or a separate desktop runtime. A native Windows `.exe` would require a packaging runtime/tool and therefore cannot meet the no-install requirement.

## Data and privacy
Tasks and notes are stored in this browser's local storage on this device. They are not synced to another device. Clearing browser data may erase them. Passwords are generated locally; avoid storing generated passwords in notes.

## Notes
- This starter version does not access Windows hardware sensors, files, or system processes.
- Weather, cloud sync, AI chat, and desktop notifications are not included yet.
