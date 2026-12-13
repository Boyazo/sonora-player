# Sonora — iPhone offline player

This folder is a complete static Progressive Web App (PWA) bundle. It includes:

- `index.html` — the Sonora music player
- `manifest.webmanifest` — home-screen app metadata
- `sw.js` — caches the app shell for offline opening
- `icons/` — app icons for iPhone and other devices

Imported audio is stored separately in IndexedDB. The player stores audio blobs in a dedicated object store and loads only the selected song when playing, which is friendlier to large libraries than loading every audio blob into the page at startup.

## Publish it securely (required for service worker/offline installation)

A local `index.html` opened from Files is not enough for an installable offline web app. Sonora must be served from an HTTPS website. One straightforward way is GitHub Pages:

1. Sign in to GitHub and create a new repository, for example `sonora-player`.
2. Upload the contents of this folder to the repository's top level. Make sure `index.html`, `manifest.webmanifest`, `sw.js`, and the `icons` folder are at the repository root (not inside an extra nested folder). **Do not upload your MP3s**; this repository only needs the app files. The music is imported privately into the iPhone's local browser storage.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site. The address will look like `https://YOUR-USERNAME.github.io/sonora-player/`.
6. Open that exact HTTPS address in Safari on the iPhone. Allow the page to finish loading while online.
7. In Safari, tap **Share → Add to Home Screen**. Leave **Open as Web App** enabled if that option appears, then tap **Add**.
8. Open Sonora from the new Home Screen icon while online once. The status on the page should report that the app shell is ready.
9. In Sonora, tap **Protect my library** in the Offline library protection section. Then import your audio files.

Do not change to a different website address after importing songs. Browser storage belongs to the website origin, so changing the domain or Pages URL will make the old library appear missing. The music library is local to each device; it does not sync automatically from a Chromebook to an iPhone.

## Importing a large library on iPhone

iOS does not expose the same folder-import picker used by desktop browsers. In Sonora, tap **Import songs / Files**. In the iOS Files picker, browse to the folder containing the songs, tap **Select**, choose multiple audio files, and tap **Open**. Sonora creates a dated playlist for each multi-file batch.

For 200 four-minute MP3s, plan for roughly 0.8–1.9 GB depending on bitrate. Keep additional free iPhone storage available. Importing takes time; leave Sonora open until it reports completion. The player catches storage-quota errors, but no browser app can promise unlimited storage.

## Offline use and backup notes

- First open Sonora online after publishing so the service worker can cache the app shell.
- Imported songs are saved in IndexedDB on that iPhone. They do not need to be re-downloaded on each launch.
- Use **Protect my library** and keep a separate copy of the original audio files. Safari may refuse persistent storage or the device may run low on space; storage protection is not a backup.
- Do not clear Safari website data for the Sonora site, and avoid Private Browsing.
- The service worker caches the app files, not the music. Audio files remain in the app's IndexedDB library.
- Background playback and lock-screen controls depend on iOS/Safari behavior and can vary by iOS version and power settings. Test before relying on it for long sessions.
