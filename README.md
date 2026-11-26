# HabitPacker — Android PWA starter

A personal, dark-mode habit tracker designed for Android installation as a Progressive Web App.

## Included in this first build
- Flexible weekly targets and optional preferred days
- Daily check-ins and XP per habit
- Current and best streak indicators
- Weekly progress and monthly completion statistics
- Custom rewards with XP redemption
- Daily notes
- Local browser storage
- JSON export/import backup
- PWA manifest, icon, and offline service worker

## Install on Android
A PWA must be served from a secure HTTPS website (or localhost for development). It cannot be installed directly by opening `index.html` from a ZIP.

### Easiest route: GitHub Pages
1. On a computer, create or sign in to a GitHub account.
2. Create a new repository called `habitpacker` (public is simplest for GitHub Pages).
3. Upload the contents of this folder — `index.html`, `app.js`, `manifest.webmanifest`, `sw.js`, and `icon.svg` — to the repository root.
4. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the HTTPS site.
6. Open the published site in Chrome on your Android phone.
7. Open Chrome's ⋮ menu and choose **Install app** or **Add to Home screen**.

You can also use another HTTPS static host. Keep all five files together in the same folder.

## Data and privacy
Habit data is stored in localStorage in the browser profile on that device. Clearing Chrome site data or uninstalling/resetting the browser can erase it. Use **Settings → Export backup** regularly. This starter has no account, server, or cloud sync.

## Reminder limitation
This starter requests browser notification permission and can send a test notification. Its reminder check runs while the app page is active; browsers do not guarantee that a web page's JavaScript timer will run at a chosen time after the app is closed. Reliable scheduled background reminders require a native Android implementation or a push-notification service.

## Notes
- XP is awarded per completed check-in and removed if that check-in is undone.
- Weekly progress counts completed check-ins against each habit's weekly target.
- Preferred days are guidance for the schedule; if none are selected, the habit is available every day.
- This is a personal-use starter, not a security-audited product.
