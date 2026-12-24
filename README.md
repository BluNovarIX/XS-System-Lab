# XS System Lab

A lightweight, safety-first browser companion for the iPhone XS.

## Open the app

Once GitHub Pages has finished deploying, open:

https://blunovarix.github.io/XS-System-Lab/

Open the link in Safari, then use **Share → Add to Home Screen** to install the web app shortcut. The app can also be used directly in Safari or Chrome on iOS.

## Included

- Responsive dashboard designed for iPhone and desktop screens.
- Browser-level diagnostics: viewport, screen size, touch support, language, timezone, online status and secure connection.
- Best-effort links to standard iOS Settings pages.
- Network information that the browser voluntarily exposes.
- Offline app-shell caching after the first successful online visit.

## Safety and limitations

- Read-only: the app does not change iOS settings, install profiles, or modify system files.
- No jailbreak, exploit, root access, firmware changes or security bypass.
- A web page cannot access Apple's protected iOS APIs or independently verify the phone model or iOS version.
- Battery health, battery cycle count, hardware authenticity, protected thermal data and many other system metrics are not exposed to ordinary web apps.
- Settings deep links are undocumented/best-effort and may be blocked by iOS. Open Settings manually if a link does not work.
- Browser network details are limited. This app does not scan devices, capture traffic or modify network configuration.

## Deployment

This repository includes a GitHub Actions workflow that builds and deploys the static site to GitHub Pages on every push to `main`. In the repository, open **Settings → Pages** and select **GitHub Actions** as the Build and deployment source if GitHub has not selected it automatically. Then check the **Actions** tab for the Pages deployment workflow.

## Project files

- `index.html` — application.
- `manifest.webmanifest` — installable web app metadata.
- `sw.js` — offline app-shell cache.
- `assets/icon.svg` — app icon.
- `.github/workflows/deploy-pages.yml` — Pages deployment.
