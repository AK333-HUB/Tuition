TUITION WEEK — installable web app
====================================

This folder is a complete PWA (Progressive Web App):
  index.html   - the app
  manifest.json - tells Android it's an installable app
  sw.js        - service worker, caches the app so it works offline
  icons/       - app icons

IMPORTANT: To get the real "Install" prompt and offline support, these
files need to be served over HTTPS. Opening index.html directly by
double-tapping it will show the app, but Android won't offer to
"install" it — the service worker and install prompt require a
real https:// address.

The easiest free way to get one (takes about 5 minutes):

1. Go to github.com and create a free account if you don't have one.
2. Create a new repository (e.g. "tuition-widget"), keep it Public.
3. On the repo page, click "Add file" → "Upload files", and drag in
   index.html, manifest.json, sw.js, and the icons folder.
   Commit the upload.
4. Go to the repo's Settings tab → Pages (left sidebar).
5. Under "Build and deployment", set Source to "Deploy from a branch",
   Branch to "main" and folder to "/ (root)", then Save.
6. Wait about a minute, then GitHub will show a URL like:
   https://yourusername.github.io/tuition-widget/
7. Open that link on your Android phone in Chrome.
8. Chrome will show an "Install app" banner (or use the ⋮ menu →
   "Add to Home screen" / "Install app"). Tap it.
9. The app now sits on your home screen with its own icon, opens
   full-screen with no browser bar, and keeps working even offline.

Editing your schedule (name, time, add/remove classes) still works the
same way inside the installed app — tap "Edit" in the top right.
