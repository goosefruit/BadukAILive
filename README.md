# Live Baduk AI — Android starter project

This is the first runnable-source milestone for the requested app: offline-first Android (phone + tablet), physical-board camera view, and a live camera overlay. It is intentionally honest about what is not implemented yet: the current build does **not** recognize stones or run KataGo, and it does not display fabricated AI recommendations.

## Current milestone (0.1.0)
- Native Android app (min SDK 26; phone/tablet layouts adapt through Android sizing).
- CameraX live rear-camera preview.
- Manual four-corner board calibration: tap top-left, top-right, bottom-right, bottom-left.
- 19×19 grid overlay using bilinear interpolation as a calibration preview.
- Reset calibration.

## Open in Android Studio
1. Open this folder in Android Studio (current stable version with Android Gradle Plugin 8.7.3 support).
2. Allow Gradle sync and install Android SDK Platform 35 if prompted.
3. Connect an Android phone/tablet, grant camera permission, and run `app`.

## Next engineering milestones
1. Replace bilinear display calibration with a camera-frame homography and persistent calibration.
2. Add image sampling / stone classification, temporal filtering, and move legality checks.
3. Add an Android-native KataGo backend (NDK/JNI or an Android-compatible native build), model download/import flow, GTP protocol adapter, and local analysis queue.
4. Project the KataGo top move and principal variations onto the calibrated camera frame.
5. Add SGF recording, undo/correction controls, and support for 9×9 / 13×13 boards.

## Important technical note
KataGo needs both a compatible engine binary and a neural-network model. Neither is bundled in this starter project. The Android build and model choice must be validated against device ABI, available RAM, thermal limits, and model licensing before claiming offline AI support. Camera calibration here is a first-pass bilinear approximation, not production-grade perspective rectification.
