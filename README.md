# Run Master India V5 — Railway Runner

This is a browser-based Three.js prototype for mobile web / GitHub Pages.

## V5 features
- Three parallel railway tracks with sleepers and steel rails.
- Three playable lanes across the central track area.
- Procedurally-built blue/cream locomotive obstacles that approach the player from ahead.
- Player lane switching, jump and slide controls.
- Coins, barriers, crates, overhead gates, score and locally saved best score/coins.
- Mobile touch buttons and swipe gestures.
- PWA manifest and service worker shell cache.

## Important limitations
- This is an original procedural 3D prototype, not a finished commercial Unity game.
- The train and runner are built from basic Three.js geometry, not detailed Blender assets.
- Three.js is loaded from jsDelivr, so an internet connection is required for the 3D engine on first load.
- Google/email login, online leaderboard, cloud save, ads, and real multiplayer are not implemented.
- Test on the target Android phone before sharing publicly.

## Publish on GitHub Pages
Upload/replace `index.html`, `manifest.webmanifest`, `sw.js`, and the complete `icons` folder at the repository root. Commit the changes, wait for GitHub Pages, then refresh the game site.
