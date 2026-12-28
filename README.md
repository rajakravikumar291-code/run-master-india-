# Run Master India 3D — V4 prototype

## What is included
- Three.js real-time 3D scene with perspective camera, railway track, rails, sleepers, city blocks, gantries and a procedural runner.
- Three lanes, lane switching, jump, slide, coins, obstacles, distance, speed progression, best score and coin persistence.
- Guest player profile stored locally on the device.
- Google and Email login buttons are UI placeholders. They are NOT live authentication until Firebase is configured.
- PWA manifest, service worker and app icons.

## Run
Host the folder on HTTPS (GitHub Pages works). Three.js is loaded from jsDelivr CDN, so the first load requires internet. Do not open index.html directly as a file.

## Enable real Google + Email login (Firebase required)
1. Create a Firebase project at https://console.firebase.google.com/.
2. Add a Web app and copy its Firebase config.
3. Enable Authentication > Sign-in method > Google and Email/Password.
4. Add your GitHub Pages domain under Authentication > Settings > Authorized domains.
5. The current build keeps login buttons as honest placeholders; integrate Firebase Auth SDK with your project's config before advertising online account login. Do not publish API secrets or service-account keys in this repository. Firebase web config is public client configuration, but apply authorized-domain restrictions and security rules.
6. For cross-device score/profile sync, create Firestore and write security rules so each user can read/write only their own document.

## Notes
- This is a playable 3D prototype, not a production-scale Subway Surfers clone. Art is procedural and original; no Subway Surfers assets or code are included.
- Google Play release still requires Android packaging, testing, privacy policy, signing and Play Console compliance.
