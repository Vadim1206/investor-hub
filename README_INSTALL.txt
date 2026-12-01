INVESTOR HUB — v7 CONNECTION + ANDROID INSTALL FIX

This is a replacement package for the existing GitHub Pages project site:
https://vadim1206.github.io/investor-hub/

WHAT HAS CHANGED
1. News and learning article searches now use GDELT's documented JSONP response format instead of browser fetch. If the compact feed cannot connect, the app automatically tries GDELT's embeddable HTML article list and provides a direct-open link.
2. Market charts now use TradingView's documented Advanced Chart widget embed script rather than the older /widgetembed/ URL.
3. Android installation has been improved:
   - Install Investor Hub button is always visible.
   - If Chrome provides its install prompt, the button opens it.
   - If not, the button gives device-specific manual installation instructions.
   - The manifest uses explicit /investor-hub/ paths, a stable app id and the app icons.
   - The service worker registers with the exact GitHub Pages project scope.
4. Service worker cache is v7. It updates app navigation from the network when online and keeps a cached app available offline.

HOW TO UPDATE
1. Download and extract this ZIP.
2. In the existing GitHub repository, upload all extracted files to the repository root and replace the old versions.
3. Commit the changes.
4. Wait for GitHub Pages to publish.
5. On Android, open the site in Google Chrome (not an in-app browser), refresh once, then press Install Investor Hub or use Chrome ⋮ > Install app.
6. On Windows Edge, refresh with Ctrl+F5 and use Install Investor Hub.

KEEP THESE TOGETHER IN THE REPOSITORY ROOT
- index.html
- manifest.webmanifest
- service-worker.js
- icon-192.png (in repository root)
- icon-512.png (in repository root)

IMPORTANT
- News and charts need internet access and can still be unavailable if GDELT or TradingView is blocked by the network or temporarily down.
- If the GDELT JSONP request is blocked, the app tries GDELT's own HTML list inside the news panel; if that is blocked too, use the direct-open link shown.
- Built-in learning lessons and local portfolio data remain stored in the browser on each device. The app does not sync data automatically between phone and computer. Export/import a backup to transfer it.
- Some Android browsers install only a home-screen shortcut. For a full Android app-style installation, use Chrome on a device with Google Play Services or Samsung Internet on a Samsung phone.


IMPORTANT ICON PATH CORRECTION v8
Your existing GitHub repository currently has icon-192.png and icon-512.png directly in its main/root folder, not inside an icons/ folder. This v8 package has been corrected to use those root-level paths. Keep both PNG files beside index.html, manifest.webmanifest and service-worker.js. Do not create an icons folder for these two images.


V8 ICON LAYOUT: Your GitHub repository currently stores icon-192.png and icon-512.png directly in the repository root. This package uses that same layout. Keep both PNG files beside index.html, manifest.webmanifest and service-worker.js. Do not put them inside an icons/ folder.
