---
name: expo-ios
description: dev-infra platform module. iOS target for the Expo app — Apple Developer Program, Xcode/CocoaPods/fastlane toolchain on macOS, signing credentials via EAS, a first development build, and dev builds on a physical iPhone (device registration, ad hoc profile, local build, install; free Personal Team fallback). Use when adding iOS or when iOS builds/signing fail on setup issues.
---

# Module: expo-ios

Steps run with `${CLAUDE_PLUGIN_ROOT}/skills/bootstrap/references/step-protocol.md`.

**Requires:** expo

## Decisions

- **Apple Developer Program** — $99/year; needed for real devices, TestFlight, App Store
  (not for the simulator). Individual enrollment is fine for personal use. If the user doesn't
  have it yet: continue with simulator-only, mark device steps `deferred`.

## Steps

1. **Apple Developer + Team ID** — Team ID is a 10-character code (e.g. `A1B2C3D4E5`); not a secret.
   Check (automatic, try first): the Team ID is the `OU` of a signing certificate in the keychain:
   `security find-certificate -a -c "Apple Development" -p | openssl x509 -noout -subject` (also try
   "Apple Distribution"); or Xcode accounts: `defaults read com.apple.dt.Xcode IDEProvisioningTeams`.
   If several teams show up, ask which one. Nothing found → ask the user:
   - **Has a paid membership:** open https://developer.apple.com/account → sign in with the Apple ID
     used for the membership → section **Membership details** → copy **Team ID**.
     (Or App Store Connect → top-right name → Edit Profile shows Team ID too.)
     Check the account page says **Apple Developer Program** with an expiration date: if it only
     shows "Apple Developer Agreement", it's a free account and has no distribution team.
   - **Enrollment pending:** no Team ID until Apple approves (hours to ~2 days; emails about
     identity verification). Mark `deferred: Apple enrollment pending`; simulator builds work meanwhile.
   - **Not enrolled:** https://developer.apple.com/programs/enroll/ — $99/year, Apple ID with
     two-factor auth, individual enrollment is fine for personal use (organization needs a D-U-N-S number).
   Send back: the Team ID. Record: `apps.mobile.apple_team_id` and the DEVINFRA.md row note.
2. **Xcode** — Check: `xcode-select -p` is inside `Xcode.app`; `xcodebuild -checkFirstLaunchStatus` exits 0.
   User: install Xcode from the App Store; then, in a separate terminal (sudo needs a TTY):
   `sudo xcode-select -s /Applications/Xcode.app && sudo xcodebuild -runFirstLaunch`.
3. **Simulator runtime** — Check: `xcrun simctl list runtimes` has an iOS runtime.
   Configure: `xcodebuild -downloadPlatform iOS` (several GB; non-interactive, Claude can run it).
4. **CocoaPods + fastlane** — Check: `pod --version`, `fastlane --version`.
   Configure: `brew install cocoapods fastlane`.
5. **Credentials** (needs step 1; not needed for simulator builds) — Check: the user confirms (`eas credentials` is interactive only).
   User (separate terminal; interactive Apple login + 2FA): `cd <repo>/apps/mobile && eas credentials --platform ios`
   → profile `development` → "Build Credentials: Manage everything needed to build your project" → sign in →
   let EAS create the Distribution Certificate and Provisioning Profile. Device registration
   (`eas device:create`) is only needed for ad-hoc installs on a physical iPhone; skip for simulator-only.
   If Apple rejects the CLI login (EAS uses Apple's unofficial login API; it fails intermittently and usually
   recovers within hours): mark `deferred`, continue with simulator builds, and offer the **App Store Connect
   API key** path (no Apple ID login; also what CI and `eas submit` should use):
   User: https://appstoreconnect.apple.com/access/integrations/api → Team Keys → + → name `eas`, role
   App Manager → download the `.p8` (secret: keep it local, never in chat/repo). Send back Key ID + Issuer ID.
   Then (separate terminal) `eas credentials --platform ios` → App Store Connect: Manage your API Key →
   add the key (path to .p8, Key ID, Issuer ID); EAS uses it for certificates and profiles from then on.
6. **First build** — Configure: simulator build locally (no Apple credentials needed; can run while step 5 is pending):
   `cd apps/mobile && eas build --local --platform ios --profile development-simulator --non-interactive --output <scratch>/app.tar.gz`
   Takes ~10–20 min the first time. Install: unpack, `xcrun simctl boot <udid> && open -a Simulator`,
   `xcrun simctl install booted <App>.app`. A dev-client build needs Metro (`npx expo start --dev-client`)
   and is opened with `xcrun simctl openurl booted "exp+<slug>://expo-development-client/?url=http%3A%2F%2F127.0.0.1%3A8081"`;
   iOS then shows an "Open in <app>?" dialog that only a tap (user or Maestro) can confirm.
7. **Physical iPhone** (needs steps 1 and 5; for manual testing on a real device) —
   a. **Device ready** — Check: `xcrun devicectl list devices` shows it `available (paired)`, and
      `xcrun devicectl device info details --device <id> | grep developerModeStatus` is `enabled`.
      User: connect by USB, unlock, tap **Trust**; Settings → Privacy & Security → **Developer Mode** → on → restart.
   b. **Registered with the team** — Check: `eas device:list --apple-team-id <team> --non-interactive` lists the
      UDID (`hardwareProperties.udid` in `devicectl … info details`). Configure (user, separate terminal):
      `eas device:create` (QR / link opened on the phone, or enter the UDID).
   c. **Ad hoc profile contains the device** — the `development` profile is `distribution: internal`, so EAS signs it
      ad hoc. Check: user runs `eas credentials --platform ios` → `development` and the screen lists the device under
      *Provisioned devices*. Configure: same command → Build Credentials → **All: Set up all the required credentials**.
      The bundle ID is not asked: it comes from the profile's `APP_VARIANT` (`<bundle>.dev`). Answer **reuse** to an
      existing Distribution Certificate (Apple allows only a few per team; one cert can sign many apps).
      A device registered later is added to the profile on the next `eas credentials` / `eas build`.
   d. **Apple WWDR G3 intermediate** (signing on this Mac) — certificates issued since 2021 chain through WWDR **G3**;
      without it `security find-identity -v` hides the identity and a local build fails in *Prepare credentials* with
      "Distribution certificate with fingerprint … hasn't been imported successfully". Check:
      `security find-certificate -a -c "Apple Worldwide Developer Relations" -p | openssl x509 -noout -subject` shows
      `OU=G3` (the old G1 without OU expired in 2023). Configure (confirm the download first):
      `curl -sSfLO https://www.apple.com/certificateauthority/AppleWWDRCAG3.cer`, check it chains to Apple Root CA
      (`openssl verify -CAfile <(security find-certificate -a -c "Apple Root CA" -p /System/Library/Keychains/SystemRootCertificates.keychain) <(openssl x509 -inform DER -in AppleWWDRCAG3.cer)`),
      then `security import AppleWWDRCAG3.cer -k ~/Library/Keychains/login.keychain-db` (no sudo).
   e. **Build locally** (still uses the credentials stored on EAS, so step 5 must be done; ~10–15 min):
      `cd apps/mobile && eas build --local --platform ios --profile development --non-interactive --output <scratch>/app.ipa`
      An `expo doctor` version-mismatch failure early in the log is not fatal; read the phase that actually failed.
   f. **Install and run** — `xcrun devicectl device install app --device <id> <scratch>/app.ipa` (the CoreDevice
      identifier from `devicectl list devices`, not the UDID). The phone reaches Metro over Wi-Fi (same network as the
      Mac): `npx expo start --dev-client`, then scan Metro's QR code with the iPhone camera, or open the app and pick
      the server; allow **Local Network** access when iOS asks.
   g. **Fallback: free Personal Team** (when the paid account can't sign in — e.g. Apple's 2FA can't reach a
      device or SMS is refused — or for a throwaway test app). Status: **not validated yet**; WebDriverAgent
      signing with a Personal Team is (see `e2e-maestro` references/appium-ios-device.md).
      - User: Xcode → Settings → Accounts → **+** → any Apple ID (the one on the iPhone gets its 2FA code there) →
        a *Personal Team* appears; select it → Manage Certificates → **+** → Apple Development (if none).
        Team ID: `defaults read com.apple.dt.Xcode IDEProvisioningTeamByIdentifier` (`isFreeProvisioningTeam = 1`).
      - Use a **new bundle ID** for it (e.g. `<bundle>.personal`, a separate `APP_VARIANT`): don't reuse a bundle ID
        that belongs to another app or to the paid team — an App ID registered to one team can't be used by another,
        so the paid team will need its own ID later anyway.
      - EAS can't sign with a free team; build with Xcode signing instead: set `ios.appleTeamId` to the Personal Team
        for that variant, then `APP_VARIANT=<variant> npx expo run:ios --device <udid>` (Expo CLI turns on automatic
        signing, Xcode registers the App ID and device, builds, installs).
      - User, first launch: Settings → General → VPN & Device Management → the developer app → **Trust**.
      - Limits: the profile expires after **7 days** (rebuild and reinstall from the Mac), **3** such apps per device,
        ~10 new App IDs per 7 days; capabilities that need the paid program (Push, Sign in with Apple, iCloud, …)
        are unavailable — check Apple's *Supported capabilities* table. No TestFlight or App Store.
      - Switching to the paid team later: change `appleTeamId` (and the bundle ID) for the variant and go through
        steps 7b–7f.
      Record the choice in DEVINFRA.md (variant, bundle ID, team) so the paid setup is not mistaken for done.

## Done when

The dev variant (`<bundle>.dev`) launches in the simulator; device build installs and runs on a registered iPhone if step 1 is done (or on the Personal Team fallback, step 7g).
