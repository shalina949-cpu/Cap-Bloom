VELOURA - installable app (PWA)

WHAT THIS IS
A complete static web app. No build step, no server code, no API keys.
Files: index.html, manifest.webmanifest, sw.js, and the icons. Keep them all together in the same folder.

HOW TO PUBLISH (for you or another AI agent)
1. Upload ALL files in this folder to the root of a static host that serves over HTTPS
   (Netlify Drop, GitHub Pages, Cloudflare Pages, Tiiny.host and similar all work).
2. Return the public HTTPS link. Do not edit the files.
The app can only be installed from a real https:// link, not from a file on a computer.

HOW PEOPLE INSTALL IT
- Android (Chrome): open the link, tap "Install app" on the home screen of Veloura, or Menu > Install app.
- iPhone/iPad (Safari): open the link, tap Share, then "Add to Home Screen".
- Desktop (Chrome/Edge): click the install icon in the address bar.
After install it opens full screen with its own icon and keeps working offline.

NOTES
- Fonts load from Google Fonts the first time and are then cached for offline use.
- Each person's tasks, memories and goals stay in their own browser/device only. There is no cloud sync.
- To release a new version, change the cache name in sw.js (veloura-v1 -> veloura-v2) so devices update.
