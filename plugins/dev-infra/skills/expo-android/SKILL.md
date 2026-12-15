---
name: expo-android
description: dev-infra platform module. Android target for the Expo app — where Android builds run (Windows laptop via WSL2, or this machine), JDK 17 + Android SDK, keystore via EAS, internal distribution, and optional Google Play Console. Use when adding Android or when Android builds fail on setup issues.
---

# Module: expo-android

Steps run with `${CLAUDE_PLUGIN_ROOT}/skills/bootstrap/references/step-protocol.md`.

**Requires:** expo

## Decisions

- **Where Android builds run** — Windows laptop runner (WSL2, see `runners`), this machine, or both.
  Toolchain steps 1–2 apply only to machines that build Android; skip them on this machine otherwise.
- **Google Play Console** — not needed to build or to install on devices (APK / EAS internal
  distribution). Needed only for publishing. $25 one-time, identity verification takes days, and new
  *personal* accounts must run a closed test (≥12 testers, 14 days) before a production release.
  Recommend registering ~1 month before the first planned Play release; record as an open item.

## Steps

1. **JDK 17** — Check: `java -version` reports 17. Configure (macOS, no sudo): `brew install openjdk@17`, then
   `JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home` (or `brew install --cask zulu@17`);
   (WSL/Ubuntu): `sudo apt install openjdk-17-jdk`.
2. **Android SDK** — Check: `$ANDROID_HOME/platform-tools` and `$ANDROID_HOME/build-tools` exist.
   macOS without Android Studio: `brew install --cask android-commandlinetools`
   (`ANDROID_HOME=/opt/homebrew/share/android-commandlinetools`); WSL: the command-line tools zip.
   Packages — read the versions from the RN template (`node_modules/react-native/gradle/libs.versions.toml`:
   compileSdk, buildTools, ndkVersion); for RN 0.86: `sdkmanager "platform-tools" "platforms;android-36"
   "build-tools;36.0.0" "ndk;27.1.12297006" "cmake;3.22.1"`.
   User: accept the licenses in their own terminal (`sdkmanager --licenses`) — never pipe `yes`.
   Add `ANDROID_HOME`, `ANDROID_SDK_ROOT` and `JAVA_HOME` to the shell profile (and the runner's `.env`, see `runners`).
   The Android Studio route (`brew install --cask android-studio`, open once) also works and adds the emulator.
3. **Keystore** — Check: `eas credentials --platform android` shows a keystore for the build profile.
   Configure: EAS generates it on the first build (even with `--non-interactive`: "Created keystore", stored on
   Expo's servers); back it up via `eas credentials` (losing it blocks Play updates).
4. **First build** — internal APK on the build machine:
   `cd apps/mobile && eas build --local --platform android --profile development --non-interactive --output app.apk`.
   Disk: the local build copies the monorepo to a temp dir and builds 4 ABIs — keep ≥15 GB free, or it fails in
   `:app:packageDebug` with "No space left on device". For a phone-only dev build, build its ABI only:
   `ORG_GRADLE_PROJECT_reactNativeArchitectures=arm64-v8a eas build --local ...` (also much faster). The full build
   (all 4 ABIs) is ~250 MB for a debug APK and ~8 min of Gradle with a warm cache.
   First Gradle run ~10 min; an `expo doctor` failure in the log is not fatal.
5. **Physical phone** (if used) — Settings → About → tap *Build number* 7× → Developer options → **USB debugging**;
   accept the RSA prompt; `adb devices` shows `device`. Install: `adb -s <serial> install -r app.apk`; reach Metro
   on the Mac with `adb -s <serial> reverse tcp:8081 tcp:8081`. Samsung with Secure Folder: `pm list packages`
   needs `--user 0`. Grant camera/microphone in the app's own prompt on the phone (the user, not a test).
6. **Emulator** (for tests without a phone; on the build Mac) — the image must match the host CPU: Apple Silicon →
   `arm64-v8a`, Intel / Windows / WSL runners → `x86_64` (so a full 4-ABI build serves both).
   Configure (~5 GB with the image; confirm the download): `sdkmanager "emulator" "system-images;android-36;google_apis;arm64-v8a"`,
   `echo no | avdmanager create avd -n <name> -k "system-images;android-36;google_apis;arm64-v8a" -d pixel_7`
   (the "Could not load devices … devices.xml" errors are harmless). Boot in its own terminal:
   `$ANDROID_HOME/emulator/emulator -avd <name> -no-boot-anim -no-audio`; ready when
   `adb -s emulator-5554 shell getprop sys.boot_completed` is `1`. Install and `adb reverse` as in step 5.
7. **Google Play** (if decided) — User: https://play.google.com/console/signup; create the app with the prod
   package name; for automated submit, a service account JSON key stored as an EAS secret.

## Done when

The dev APK installs and launches on a device or emulator; Play status recorded (done / deferred).
