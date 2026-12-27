# Android integration status

This branch is the integration work area. The default `main` branch is intentionally untouched.

## Source inspection

The source archives supplied for this project were inspected locally:

- Xash3D FWGS: Android application under `android/`; launcher activity is `su.xash.engine.XashActivity`.
- TF15 client: Android application under `android/`; native client target is named `client` (Android shared object is expected to be `libclient.so`).
- TF15's current Android `MainActivity` checks for `su.xash.engine` / `su.xash.engine.test` and starts the separately installed Xash3D activity. This is the two-app dependency that must be removed.
- TF15 sets the Xash `gamelibdir` intent extra to its own `nativeLibraryDir`. Xash reads that value into `XASH3D_GAMELIBDIR`.

## Intended single-APK architecture

Use the Xash3D Android application as the only Android package and launcher. Build the TF15 native client for the same Android ABIs and package its `libclient.so` beside the engine libraries in the Xash APK. Launch Xash3D with the TFC game directory and the packaged native-library directory as the game-library directory. Keep the user's legally obtained `valve/` and `tfc/` game data outside the repository and APK.

## Remaining engineering and verification

1. Confirm the exact TF15 CMake Android output path and ABI set for the pinned source revisions.
2. Add a Gradle/CMake integration step that stages the TF15 client library into Xash3D's Android JNI library source set without overwriting engine libraries.
3. Add a single-app launch path that opens `tfc` directly and does not check for or launch a separately installed Xash3D package.
4. Build debug APKs for the supported ABIs in GitHub Actions; inspect the APK contents to verify both engine and client libraries are present for each ABI.
5. Test on a real Android device with user-provided TFC data. A successful compile alone is not proof that gameplay launches correctly.

## Important limitation

The source archives do not contain the proprietary Team Fortress Classic game data. This repository must not bundle Valve's `valve/` or `tfc/` data. The APK build can be distributed separately from those user-supplied files.

No combined APK is claimed at this stage.
