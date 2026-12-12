# Latest update — 2026-12-12

## Implemented in this source update

### Feature 1 — immersive AppPilot website surface
- Reworked `AppPilotActivity` as a full-screen, browser-chrome-free WebView surface.
- Kept website-owned navigation, links, menus, buttons, forms and normal touch scrolling available.
- Enabled JavaScript, DOM storage, cookies, wide viewport, multiple-window support and browser zoom controls (without visible zoom buttons).
- Routed `target=_blank` / `window.open` pages into the same WebView surface.
- Added page progress, a 45-second slow-load message, retry-on-error, main-frame HTTP error handling and strict SSL certificate failure handling.
- Added JavaScript alert/confirm dialogs and HTML fullscreen video support.
- Back navigates WebView history first; no browser toolbar/address/menu is displayed.
- External URI schemes are handed to Android; only HTTP(S) website content is kept inside the WebView.

### Accessibility onboarding
- Added `AccessibilityGuideActivity`, which explains the permission before opening Android Accessibility Settings.
- Main screen Accessibility button now opens the explanation first.
- Admin can edit one global disclosure at `apppilot/config/accessibilityDisclosure`; connected devices sync it to local preferences.
- Default disclosure describes accessible UI reading/actions and possible screen sharing. Admin must keep custom text truthful and specific.

### Build workflow correction
- Updated `.github/workflows/build-android.yml` to install Android SDK 36, matching `compileSdk = 36`.
- Replaced the invalid `version = release(37)` validation with a `compileSdk = 36` check.

## Preserved
- Existing original vitRemote local HTTPS/PIN controller code and its activities/services.
- Existing Firebase AppPilot bridge and independent feature package selections/switches.
- Existing MediaProjection, WebRTC capture, Accessibility service, physical shield and best-effort Kiosk logic.
- Existing Admin local preview and Firebase controls.

## Not implemented / requires a separate safe update
- Remote app-icon hiding is not enabled by this update. A remote hide must never silently conceal the app. Any future visibility control must require an explicit on-device confirmation and provide a dependable recovery route; Android launchers may also behave differently.
- Full WebView compatibility with every website cannot be guaranteed. Sites that block embedded browsers, depend on unsupported browser APIs, require special native app handoffs, or reject WebView login may still require Chrome or the site's native app.

## Validation status
- Static source review and targeted file checks only.
- A local Gradle build was attempted but could not start because this environment could not resolve `services.gradle.org` (network unavailable). Therefore no APK build, install test, Android-device test, or zero-error claim is made.
- Run the GitHub Actions workflow after committing these files. Then test scrolling, taps, menus, login/session persistence, pop-ups, Back history, slow-network retry and fullscreen media on the actual Android phone.
