# Run Master India — mobile publishing pack

This package is PWA-ready. It contains the game, web app manifest, offline service worker and 192/512 icons.

## Phone-only publishing route (GitHub Pages)
1. Download and extract this ZIP on your phone (Files app / ZArchiver).
2. Sign in or create a GitHub account at https://github.com.
3. In GitHub, create a **public** repository named `run-master-india`.
4. In that repository choose **Add file → Upload files**. Upload the *contents* of this folder: `index.html`, `manifest.webmanifest`, `sw.js`, and the `icons` folder (with both PNG files). Commit the upload.
5. Open repository **Settings → Pages**. Under Build and deployment choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
6. Wait for the Pages deployment to finish. Your game URL will look like `https://YOUR-USERNAME.github.io/run-master-india/`.
7. Open that URL on your phone in Chrome. Test the game, rotate/resize, close and reopen, and check that it works offline after first load.
8. Open https://www.pwabuilder.com, paste your HTTPS game URL, start, inspect the PWA report, then use Package for Stores → Android if available. Download the Android package output.
9. A Play Store release needs a signed Android App Bundle (AAB), not just a website link. Follow PWABuilder's Android packaging instructions and validate the generated package. If signing/build steps require a cloud build or Android Studio, we may need a browser-based build service or a computer at that final stage.

## Important
- Do not publish until testing on multiple screen sizes and fixing bugs.
- No AdMob, tracking or account features are included.
- Publish a privacy policy and accurately complete Play Console Data safety and content rating forms.
- Google Play developer registration has a one-time fee; confirm current fee and identity/testing requirements in Play Console.
- This is an original simple pseudo-3D game prototype, not a full 3D-engine game.
