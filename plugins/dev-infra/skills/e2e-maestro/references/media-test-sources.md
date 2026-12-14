# Camera and microphone in E2E tests: bundled test files

Validated on virtual-barber (2026-12, Expo SDK 57, iOS Simulator; Maestro flow `.maestro/media.yaml`).

## Why

- Maestro can't inject camera frames or microphone audio, on any platform.
- The iOS Simulator has **no camera** (preview is black, capture fails); its microphone is the Mac's — not deterministic.
- Maestro doesn't run on physical iPhones (see SKILL.md step 3).

So the substitution happens **inside the app**: a dev-only switch makes the media code read bundled files instead
of the device, and the screen shows what downstream code received (frame size, audio duration), which the flow asserts.
Real camera and microphone stay a manual check on a physical device.

## Shape

| Piece | Where | Notes |
|---|---|---|
| Test files | `apps/mobile/assets/media/test-video.mp4`, `test-audio.wav` | Small (≈60 KB + 170 KB). Known values: 640×480, 30 fps, 3 s, frame number burnt in; 440 Hz, exactly 2.0 s |
| Generators | `apps/mobile/scripts/media/make_video.swift`, `make_audio.py` | No ffmpeg needed: AVAssetWriter (`swift make_video.swift out.mp4`) and Python `wave` |
| Source switch | `src/media/test-sources.ts` | `MediaSourceKind = 'device' \| 'file'`; switch shown only when `__DEV__` (or `EXPO_PUBLIC_MEDIA_SOURCE=file`, which also makes files the default) |
| Video | `expo-video` | File mode: `useVideoPlayer(TEST_VIDEO)` looping + muted in a `VideoView` where the camera preview would be; "capture" = `player.generateThumbnailsAsync(player.currentTime)` → `{ width, height }` (usable as an `expo-image` source) |
| Camera | `expo-camera` | Device mode: `CameraView` ref → `takePictureAsync()`; `useCameraPermissions()` |
| Microphone | `expo-audio` | Device mode: `requestRecordingPermissionsAsync()`, `setAudioModeAsync({ allowsRecording: true, playsInSilentMode: true })`, `useAudioRecorder(RecordingPresets.HIGH_QUALITY)` → `prepareToRecordAsync()`, `record()`, `stop()`, `recorder.uri` |
| One measuring path | `measureAudioDuration(source)` | `createAudioPlayer(source)`, wait for `playbackStatusUpdate` with `isLoaded && duration > 0`, then `remove()`. Used for both the test file and the recording, so file mode exercises the same code |

Config plugins in `app.json` (native change → new dev builds for simulator and device):

```json
["expo-camera", { "cameraPermission": "Allow $(PRODUCT_NAME) to use the camera.",
                  "microphonePermission": "Allow $(PRODUCT_NAME) to use the microphone.", "recordAudioAndroid": true }],
["expo-audio", { "microphonePermission": "Allow $(PRODUCT_NAME) to use the microphone." }],
"expo-video"
```

Install with `npx expo install expo-camera expo-audio expo-video expo-asset`.

## Flow

```yaml
- tapOn: "Media"                                   # inside the usual retry after bundle load
- runFlow:
    when: { notVisible: "source: test file" }
    commands: [{ tapOn: { id: "media-source-toggle" } }]
- tapOn: { id: "media-capture-frame" }
- extendedWaitUntil: { visible: { id: "media-frame-result" }, timeout: 15000 }
- assertVisible: "frame: 640x480 (test file)"
- tapOn: { id: "media-record-audio" }
- extendedWaitUntil: { visible: { id: "media-audio-result" }, timeout: 15000 }
- assertVisible: "audio: 2.0 s (test file)"
```

## Going further

- **Live frame processing** (ML on every frame, `react-native-vision-camera` frame processors, or a custom native
  module): same idea one layer down — the native module takes a frame source interface; in debug builds a file
  source decodes the test video (`AVAssetReader` on iOS, `MediaExtractor` + `MediaCodec` on Android) and pushes the
  same pixel buffers the camera would. Unit-test the processing natively (XCTest / JUnit) on those frames.
- **Audio streams** (speech, levels): feed PCM from the WAV through the same callback the microphone uses;
  assert on results (recognised text, level range), not on timing.
- **Physical rig** (phone on a stand facing a monitor/speaker): only for a few end-to-end checks of the real
  sensors — lighting, focus and sync make it flaky.
