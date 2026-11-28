# AuraWall — Android-ready wallpaper app (PWA)

AuraWall is a responsive, installable wallpaper app designed for Android phones.

## Features
- Premium dark UI with responsive wallpaper grid
- 9 curated categories and live search
- Save/favorites stored on your device
- Wallpaper preview, download link, featured daily pick
- Sort controls, empty states, keyboard accessibility
- PWA manifest and service worker for home-screen installation and shell caching

## Run on Android
1. Extract this ZIP.
2. Host the folder on an HTTPS static host (GitHub Pages, Netlify, or any HTTPS web host).
3. Open the hosted `index.html` in Chrome on Android.
4. Tap Chrome menu (⋮) → **Install app** or **Add to Home screen**.

For local testing, run a static server from this folder, e.g. `python -m http.server 8000`, then open the local address on a device on the same network. Service workers require HTTPS or localhost.

## Important
This deliverable is an installable Progressive Web App, not a signed native APK. This environment does not have the Android SDK/Gradle build toolchain needed to compile and sign an APK. The app uses remote Unsplash image URLs, so internet is needed to browse/download the wallpaper collection. The service worker caches the app shell; it does not bundle the full-resolution image library.
