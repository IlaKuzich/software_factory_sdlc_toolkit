# Appium on a physical iPhone

Maestro can't drive physical iPhones (see SKILL.md step 3). To let an agent check the app on a real iPhone
on its own, keep the Maestro flows for the simulator and Android, and add an Appium (XCUITest) script for the
same checks. Validated on virtual-barber (Appium 4.1, xcuitest driver 13.9, webdriverio 10.1, iPhone 14 on iOS 26).

## One-time setup

1. **Appium + driver** (no sudo): `npm i -g appium`, `appium driver install xcuitest`,
   then `appium driver doctor xcuitest` — required fixes must be 0 (applesimutils / ffmpeg are optional).
2. **Signing identity for WebDriverAgent** — Appium builds WebDriverAgent with `xcodebuild` and signs it, so the
   Mac needs an *Apple Development* certificate with its private key:
   - User: Xcode → Settings → Accounts → **+** → Apple Account. A free Apple ID gives a *Personal Team*, which is
     enough for WDA (its profile expires every 7 days; Appium rebuilds it). A paid team avoids that. If 2FA for the
     paid account can't reach a device (codes go only to devices signed in to that Apple ID, and SMS may fail),
     use the free Apple ID now and switch the team later.
   - User: select the team → **Manage Certificates…** → **+** → *Apple Development* (if none is listed).
   - Check: `security find-identity -v -p codesigning` lists `Apple Development: …`.
   - Team ID: `defaults read com.apple.dt.Xcode IDEProvisioningTeamByIdentifier` (`teamID`).
3. **iPhone** — Developer Mode on (see `expo-ios` step 7); Settings → Developer → **Enable UI Automation**.
4. **First run** — after WDA is installed, iOS refuses to launch it ("Developer App Certificate is not trusted").
   User: Settings → General → VPN & Device Management → the developer app (WebDriverAgentRunner) → **Trust**.
   Keep the phone unlocked during runs: a locked phone stops `xcodebuild` ("Unlock iPhone to Continue").

A RemoteXPC tunnel (`sudo appium driver run xcuitest tunnel-creation`) is **not** needed for sessions, taps and
assertions on iOS 18+; only crash-log collection and some DVT features use it. Ignore its warnings in the log.

## Test package

A workspace package, e.g. `packages/e2e-appium`, with `webdriverio` as a dev dependency and one script per flow
(`node media.ios.mjs`). Notes:
- pnpm 11 `minimumReleaseAge` may reject the newest webdriverio (fresh transitive deps): pin a minor (`~10.1.0`).
- webdriverio pulls browser-driver downloaders; in `pnpm-workspace.yaml` `allowBuilds`, set `edgedriver: false`
  and `geckodriver: false` (Appium does not use them).

Capabilities:

```js
{
  platformName: 'iOS',
  'appium:automationName': 'XCUITest',
  'appium:udid': UDID,                       // xcrun devicectl list devices / xctrace list devices
  'appium:bundleId': APP_ID,                 // the dev-client bundle, already installed (expo-ios step 7)
  'appium:noReset': true,
  'appium:xcodeOrgId': TEAM_ID,              // the team of the Apple Development certificate
  'appium:xcodeSigningId': 'Apple Development',
  'appium:updatedWDABundleId': '<reverse-domain>.wda',  // must be unique for a Personal Team
  'appium:allowProvisioningDeviceRegistration': true,
  'appium:wdaLaunchTimeout': 300_000,        // first WDA build takes minutes
}
```

Pass `connectionRetryCount: 0` to `remote()`: a failed WDA start does not fix itself on retry, and webdriverio's
default retries start overlapping `xcodebuild` runs.

## Writing the flow

- **Dev client**: open Metro with `mobile: deepLink` on
  `exp+<slug>://expo-development-client/?url=<encoded http://<mac-lan-ip>:8081>` (the phone reaches Metro over
  Wi-Fi, not localhost), tap the optional "Open" dialog, then the dev-menu onboarding ("Continue") and "Close" —
  the same sequence as the Maestro template.
- **Selectors**: `testID` → accessibility id (`$('~media-capture-frame')`). For text assertions use
  `-ios predicate string:type == "XCUIElementTypeStaticText" AND label CONTAINS "…"` with `{ strict: false }`:
  webdriverio 10 selectors are strict, and React Native exposes the same label on parent views and nested `<Text>`.
  A `testID` on a `View` gives an element without its own text, so assert on the text node, not the view.
- Retry the first navigation after a bundle load (the tab bar shows before JS accepts taps).
- On failure save a screenshot (`driver.saveScreenshot`) and print its path.

## Running

```bash
appium                                    # in its own terminal
npx expo start --dev-client               # Metro, in apps/mobile
UDID=<udid> TEAM_ID=<team> DEV_SERVER=http://<mac-lan-ip>:8081 pnpm --filter <pkg> e2e:ios-device
```

The first run builds WDA (~2–5 min); later runs reuse it and take well under a minute.
