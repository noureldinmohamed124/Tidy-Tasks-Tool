# Tidy — my tasks

A small task organizer that runs entirely in the browser. No accounts, no server,
no build step. Your tasks live in this browser's local storage.

## What is in this folder

    index.html            the app (one self-contained page)
    manifest.webmanifest  makes it installable
    sw.js                 service worker: offline + clean updates
    icons/                app icons (192, 512, apple-touch-icon, source svg)

Push all of it, keeping the same names and the `icons/` folder next to `index.html`.

## Putting it on GitHub Pages

1. Create a repository and put these files at its root (not inside a subfolder,
   so the addresses stay short).
2. In the repository: **Settings → Pages → Source: Deploy from a branch →
   Branch: `main`, folder `/ (root)` → Save**.
3. Wait a minute. The address is `https://<your-username>.github.io/<repo-name>/`.
4. Open it once online. That first visit stores the app for offline use.
   On a phone, use the browser's "Add to Home Screen" / "Install app".

HTTPS is on by default on Pages, which the offline part needs. If you serve it
from somewhere else, it must be `https://` or `localhost` — plain `http://`
disables the service worker (the app still works, just without offline).

## Updating it later

Replace the files and push. The next time the app is open it notices the new
version, shows a small "A new version of Tidy is ready — Reload" note, and only
switches when you tap Reload. Nothing is lost: tasks are in local storage, not
in the cached files.

`sw.js` carries a version hash that the build writes for you. If you edit these
files by hand instead, change `VERSION` in `sw.js` so browsers fetch the new one.

## Opening it without a server

Double-click `index.html`. Everything works except installation and offline
caching (browsers only allow those on a real address). Your tasks are still
saved per browser.
