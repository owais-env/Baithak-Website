# Baithak — official download website

Live site: **https://owais-env.github.io/Baithak-Website/**

Baithak is offline chat & file sharing for people nearby: one Android phone
hosts a local hotspot, guests join with two QR codes and install nothing.
This repo hosts the official download page and APKs via GitHub Pages.

## Contents
- `index.html` — landing + download page
- `privacy.html` — privacy policy
- `assets/icon.png` — app icon
- `downloads/` — official APKs (current: `BaithakHost-v0.2.0.apk`)

## Publishing a new APK version
1. Put the new file in `downloads/` (e.g. `BaithakHost-v0.3.0.apk`).
2. Get its checksum: `sha256sum downloads/BaithakHost-v0.3.0.apk`
3. In `index.html`, update the `RELEASE` object at the bottom
   (version, file, size, date, sha256) and add a release-notes line.
4. Commit and push — GitHub Pages redeploys automatically.
