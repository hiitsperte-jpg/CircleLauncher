# Circle Launcher

A clean Android home launcher: a big live clock at the top and every installed app below it as a circle-icon grid.

## Features

- Live clock and date on the home screen, refreshed every 15 seconds
- Every installed app in a 4-column grid, sorted alphabetically
- Tap an app to launch it, long-press to open its system info page
- App icons shaped into circles with Material ShapeableImageView
- Wallpaper shows through the background (transparent status and nav bars)
- No ads, no analytics, no permissions beyond listing apps

## Build

```
./gradlew assembleDebug
```

Needs JDK 17 and Android SDK 34. minSdk is 26 (the app icon is an adaptive icon).

## Releases

Push a commit to `main` whose message contains `[release]` and CI builds the debug APK, packages a source zip and publishes both to a GitHub release.

MIT License, (c) 2026 Matthew.
