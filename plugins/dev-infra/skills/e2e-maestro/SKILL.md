---
name: e2e-maestro
description: dev-infra service module (beta). Maestro end-to-end UI tests for the Expo app — Maestro CLI + Java, flows in apps/mobile/.maestro, iOS simulator, Android emulator and physical Android targets (physical iPhones via an Appium script, since Maestro can't drive them), and running them locally or on the self-hosted runners. Use when adding E2E/UI tests or when Maestro runs fail on setup issues.
---

# Module: e2e-maestro

Steps run with `${CLAUDE_PLUGIN_ROOT}/skills/bootstrap/references/step-protocol.md`.

**Requires:** expo (and expo-ios / expo-android for the platforms to test)

## Decisions

- **Where tests run** — locally only · on self-hosted runners in CI (recommended once `runners` is done)
  · Maestro Cloud (paid, no emulator upkeep).
- **Android emulator host** — the Android emulator inside WSL2 needs nested virtualization and is
  often unstable. Recommended: run the emulator on the Windows host and let WSL reach the Windows adb
  server (`.wslconfig`: `networkingMode=mirrored`; in WSL: `export ADB_SERVER_SOCKET=tcp:127.0.0.1:5037`).

## Steps (per machine that runs tests)

1. **Java 17+** — Check: `java -version`. Configure: see `expo-android` step 1 (also needed on macOS for Maestro).
2. **Maestro CLI** — Check: `maestro --version`.
   Configure (confirm; no sudo): `curl -Ls "https://get.maestro.mobile.dev" | bash`; add `~/.maestro/bin`
   to PATH in `~/.zshrc`. Maestro needs Java on PATH (`workstation` step 6) in the same shell.
3. **Target device** — `maestro list-devices` shows what Maestro can use; pick one with `maestro test --device <id>`.
   - iOS Simulator: `xcrun simctl list devices booted` has a device (boot one with `xcrun simctl boot "<name>"`).
   - **Physical iPhone: not supported** (Maestro 2.11–2.13 fails early with "Physical iOS devices are not yet
     supported"; the hidden `maestro driver-setup` is incomplete). Run Maestro on the simulator, and for the
     iPhone add an Appium (XCUITest) script with the same checks — see
     [references/appium-ios-device.md](references/appium-ios-device.md) — on the device build from `expo-ios`
     step 7. Keep the Maestro flows. Recheck Maestro on upgrades (CHANGELOG.md).
   - Android emulator: `adb devices` lists it (setup: `expo-android` step 6). Run Maestro with `ANDROID_HOME` set
     and `--device emulator-5554` when a phone is also connected. "Device … was requested, but it is not connected"
     right after the adb server restarted (a phone shows `unauthorized` until re-accepted) went away on retry with
     `ANDROID_HOME` exported.
   - **Physical Android phone**: Settings → About → tap *Build number* 7× → Developer options → **USB debugging**
     on; connect, accept the RSA prompt; `adb devices` shows it as `device` (not `unauthorized`). Let it reach Metro
     on the Mac with `adb reverse tcp:8081 tcp:8081`, so `DEV_SERVER=http://127.0.0.1:8081` works unchanged.
     Known OEM issues (Xiaomi/Redmi, Oppo/Realme "Unable to clear state"): disable *Verify apps over USB* and
     enable *Disable permission monitoring*. MDM-locked phones can't install Maestro's driver.
4. **Flows** — Check: `apps/mobile/.maestro/*.yaml`.
   Configure: flows take `APP_ID` and optional `DEV_SERVER`. A **dev-client build** has no embedded bundle,
   so the flow must connect it to Metro first; release builds just `launchApp`:
   ```yaml
   appId: ${APP_ID}
   ---
   - runFlow:
       when: { true: "${DEV_SERVER != undefined}" }
       commands:
         - openLink: "exp+<slug>://expo-development-client/?url=${encodeURIComponent(DEV_SERVER)}"
         - tapOn: { text: "Open", optional: true }   # iOS "Open in <app>?" system dialog
   - runFlow:
       when: { true: "${DEV_SERVER == undefined}" }
       commands: [launchApp]
   # A fresh dev-client install shows the dev-menu onboarding once ("Continue"), then the dev menu itself.
   - extendedWaitUntil: { visible: "Continue", timeout: 20000, optional: true }
   - tapOn: { text: "Continue", optional: true }
   - runFlow:
       when: { visible: "Toggle performance monitor" }
       commands: [{ tapOn: "Close" }]
   - extendedWaitUntil: { visible: "<first screen text>", timeout: 60000 }
   - waitForAnimationToEnd
   ```
   After a bundle (re)load the UI can appear before it accepts taps: wrap the first navigation in
   `retry` (tap, then wait for the next screen's element). Prefer `id:` selectors (`testID`).
   Run: `maestro test -e APP_ID=<bundle>.dev -e DEV_SERVER=http://127.0.0.1:8081 apps/mobile/.maestro/<flow>.yaml`
   with Metro running (`npx expo start --dev-client`). Add an `e2e:<flow>` script to the app's package.json.
   Stability: run each new flow at least twice from a cold start (`xcrun simctl terminate booted <APP_ID>` first).
   Also once after a clean reinstall (`xcrun simctl uninstall booted <APP_ID>`, then install): that is what CI sees.
   **Camera / microphone input**: Maestro can't feed media, and the simulator has no camera. Put the input behind a
   dev-only switch to bundled test files and assert what downstream code receives — see
   [references/media-test-sources.md](references/media-test-sources.md).
5. **Dev build installed** — iOS: simulator build from `expo-ios` (unpack the tar.gz, `xcrun simctl install booted <App>.app`);
   Android (emulator or phone): dev APK from `expo-android` (`adb -s <serial> install <apk>`).
6. **CI** (if decided) — add an `e2e` job to `.github/workflows/mobile-build.yml` after the build job on
   the same runner: install the artifact, boot device, `maestro test --format junit --output report.xml`,
   upload the report. Extend `runner_doctor` expectations with `maestro` and `java`.

## Done when

`maestro test` passes the smoke flow on each selected platform (Appium script for a physical iPhone).
