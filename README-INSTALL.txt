# LIFE / LOG — iPhone installation

A private, local-first personal growth tracker. It includes:
- Daily mood, energy, stress, sleep, water, movement and social check-ins
- Custom daily habits and completion tracking
- Guided journal entries
- Goals and weekly reflection
- A simple life-score snapshot, streaks and trend summaries
- XP and levels: +10 XP per habit, +15 per daily check-in, +15 per journal entry, +25 per completed goal (each action awards once)\n- Configurable check-in, journal and weekly review notification reminders while the app is open\n- JSON backup and restore

## Important: installing on iPhone
This is a Progressive Web App (PWA), not an App Store-signed native iOS app. iOS requires the app to be served from a secure HTTPS website before Safari can add it to the Home Screen.

### Free hosting route
1. Create a free account at GitHub.
2. Create a new public repository, for example `life-log`.
3. Upload all five files from this folder (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png).
4. In the repository, open Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the provided `https://...github.io/...` address in Safari on your iPhone.
7. Tap Share → Add to Home Screen → Add.

The app stores information in the browser's local storage on that device. It does not create an account or send journal content to a server. Export a JSON backup regularly. Clearing Safari website data or changing phones can remove local data unless you restore a backup. This build does not sync across devices. Reminder notifications use the browser Notification API and are only checked while the app is open; iOS does not guarantee background scheduling for this web app. Reliable background push reminders would require a hosted push service or a native iOS app.

## Privacy and wellbeing notes
The life score is a simple self-tracking summary, not a clinical assessment or diagnosis. A low score is not a judgement. Use the data to notice patterns, not to punish yourself. This app is not a substitute for professional mental-health care.
