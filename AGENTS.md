# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This repository is the **DJI Mobile SDK V4 for Android** (version 4.18). It contains documentation, API reference HTML, and a sample Android application in `Sample Code/`. There are no backend services, Docker containers, or web servers.

### Build Environment

- **JDK 11** is required. AGP 4.2.2 is incompatible with JDK 17+.
- **Android SDK** with platforms `android-33` (compileSdk) and `android-34` (targetSdk), plus `build-tools;30.0.3` and `platform-tools`.
- Environment variables `JAVA_HOME`, `ANDROID_SDK_ROOT`, and `ANDROID_HOME` must be set (configured in `~/.bashrc`).

### Build Commands

From the `Sample Code/` directory:

| Task | Command |
|---|---|
| Debug build | `./gradlew assembleDebug` |
| Release build | `./gradlew assembleRelease` |
| Lint | `./gradlew lint` |
| Clean | `./gradlew clean` |

### Important Notes

- **Lint has 15 pre-existing errors** in the original DJI sample code (permission checks, SDK version mismatch, wrong constants). These are known issues and not introduced by any agent changes. Lint will exit with code 1 due to `abortOnError` being true by default.
- **ABI filters** are `armeabi-v7a` and `arm64-v8a` only — this APK cannot run on x86 emulators.
- **No automated tests** exist in this repository (no `src/test/` or `src/androidTest/` directories with test code).
- **End-to-end testing** requires a physical DJI drone and an ARM-based Android device; it is not possible in a VM/CI environment.
- The APK output is located at `Sample Code/app/build/outputs/apk/debug/app-debug.apk` after a debug build.
- The `android-cmdline-tools` version installed is `9477386` (compatible with JDK 11). The latest version requires JDK 17+ and is incompatible with the AGP version used here.
