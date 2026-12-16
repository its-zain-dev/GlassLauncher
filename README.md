# GlassLauncher

A lightweight Android home-screen launcher with a liquid-glass visual style.

## APK downloads

The latest successful build is published in [GitHub Releases](https://github.com/its-zain-dev/GlassLauncher/releases/latest). Both debug and release APKs are attached to each build. The release APK is signed with the Android debug key and is intended for testing, not Play Store publication.

## Build

Push to `main` or `master`, or start the **Build and publish GlassLauncher APK** workflow manually from the Actions tab. The workflow restores the source bundle, installs Java 17, Android SDK 34, and Gradle 8.9, then builds both APK variants. It also uploads a 30-day workflow artifact and creates a GitHub Release.

- Application ID: `com.zen.glasslauncher`
- Minimum Android version: Android 8.0 (API 26)
- Compile / target SDK: 34
- Kotlin: 1.9.24
- Android Gradle Plugin: 8.5.2

The source snapshot used by the build is stored in `.build/` as a compressed bundle and unpacked by the workflow.
