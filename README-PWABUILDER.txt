# Ethiopian Calendar — PWABuilder-ready PWA

## Files
- `index.html`, `style.css`, `script.js`: the existing calendar app
- `manifest.json`: PWA app identity, display settings and icons
- `service-worker.js`: offline caching
- `icons/`: PWA icons

## Publish
Upload the contents of this folder to the root of the existing GitHub Pages repository (keep the files in the same root folder as the existing site). Commit to the branch used by GitHub Pages.

After deployment, verify these URLs open:
- https://abirsh2116.github.io/ethiopian-calendar/manifest.json
- https://abirsh2116.github.io/ethiopian-calendar/service-worker.js

## Package with PWABuilder
1. Open https://www.pwabuilder.com/
2. Enter: https://abirsh2116.github.io/ethiopian-calendar/
3. Run the PWA check. Resolve any blocking errors it reports.
4. Choose Package for stores > Android > Generate Package.
5. Use package ID `com.abiraraw.ethiopiancalendar` and app name `Ethiopian Calendar`.
6. For installing directly on an Android phone, select the Other Android package option if offered, then download the package and install its APK.
7. Keep the signing key and downloaded package files safe for future updates.

PWABuilder requires a publicly hosted HTTPS PWA with a web manifest. Android output is a Trusted Web Activity, which opens the live website through Chrome. The generated package is not the same as a fully native offline-first Android app; offline behavior depends on the service worker and successful caching.
