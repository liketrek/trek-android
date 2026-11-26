# TREK for Android, outside Google Play

This repository holds the Android app of [TREK](https://github.com/liketrek/TREK) as an APK, for phones that install apps from GitHub, for example with [Obtainium](https://github.com/ImranR98/Obtainium). Nothing is developed here: every release is published automatically by TREK's own release workflow.

## What you get

- The same build Google Play distributes, with the same signature. A phone can move between this APK and the Play Store version without uninstalling.
- One release per app version. A newer build of the same version replaces the APK in that release.
- A `.sha256` file next to each APK.

## Good to know

- The app connects to your own TREK server (5.1.4 or newer).
- Push notifications and TREK Cloud subscriptions use Google Play services. On a phone without them (or without microG), the app works, but without push and without buying TREK Cloud.
- To report a bug, open an issue in [liketrek/TREK](https://github.com/liketrek/TREK/issues).

## Obtainium

Add this repository's URL: `https://github.com/liketrek/trek-android`
