UMRA 1.0 - Website/PWA prototype

CONTENTS
- index.html: bilingual app interface and local repair records
- manifest.webmanifest: install metadata
- sw.js: offline cache service worker
- icon.svg: app icon

TEST LOCALLY
Open index.html in a modern browser. Some browsers only enable PWA installation and service workers on HTTPS or localhost. For reliable offline use, publish the folder to a static HTTPS host (for example GitHub Pages) and open it once while online.

INSTALL ON ANDROID
1. Publish the files to a static HTTPS website.
2. Open the website in Chrome on Android while online.
3. Open Chrome menu (three dots) and choose Install app or Add to Home screen, if offered.
4. Launch UMRA from the home screen. Open it once online before relying on offline mode.

DATA & LIMITATIONS
Repair records are stored in browser localStorage on this device only. Export a JSON backup regularly. Clearing browser/site data may erase records. This prototype does not communicate with or unlock phones, does not read device hardware automatically, and does not contain a live firmware database. USB/ADB diagnostics and native APK packaging are future development stages. Security locks must be recovered through official owner-authorised processes.
