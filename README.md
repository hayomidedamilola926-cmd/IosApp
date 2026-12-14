# Hayomide Aviator AI Pro — Android starter project

A green compact floating overlay for Android. It requests Android screen-capture permission, lets the user tap a floating `H` bubble, runs on-device ML Kit text recognition on the current captured frame, extracts visible strings such as `2.35x`, and stores detected values locally.

## Important limitations
- This is a starter source project, not a prebuilt APK.
- It reads only text that is visible and legible in the captured screen. It may miss results, misread values, or read unrelated multipliers.
- It does **not** predict the next Aviator multiplier. A history or chart cannot establish what the next independent game outcome will be.
- The current starter stores OCR detections locally but does not yet include a polished history screen or statistical charts.
- Android screen capture may capture sensitive on-screen information. Use only when appropriate; do not capture passwords, payment details, or private messages.

## Build
1. Install Android Studio on a computer.
2. Open this folder as an existing project.
3. Allow Gradle to sync and download the Android Gradle Plugin and ML Kit dependency.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install the debug APK on the Tecno Pop 10.
6. Open the app, grant “Display over other apps”, then approve Android's screen-capture prompt.
7. Switch to SportyBet and tap the green floating `H` bubble to scan the visible screen.

## Device notes
- Requires Android 8.0+ (API 26+).
- Android 14+ requires a foreground service notification while screen capture is active.
- The user must explicitly approve each screen-capture session.
- For release use, test on the target device and complete privacy, lifecycle, and Android-version testing.


## Build from your phone using GitHub Actions
You can trigger a cloud build from a mobile browser; Android Studio is not needed on the phone.

1. Create/sign in to a GitHub account at https://github.com.
2. In Chrome, create a new repository named `HayomideAviatorAIPro`.
3. Upload the contents of this ZIP to the repository, keeping folders in their original locations (including `.github/workflows/build-apk.yml`).
4. Open the repository's **Actions** tab, choose **Build Android APK**, and tap **Run workflow**.
5. When the run completes, open it and download the `Hayomide-Aviator-AI-Pro-debug` artifact. GitHub may require desktop-site mode in Chrome.
6. Extract the downloaded artifact ZIP and tap `app-debug.apk` to install. Android may ask you to allow installs from Chrome/Files.

If GitHub's web uploader hides dot-folders such as `.github`, create the workflow file in GitHub using **Add file > Create new file** and name it `.github/workflows/build-apk.yml`, then paste the workflow from this project.

This cloud build workflow is provided as a convenience and has not been run or validated in this environment. A successful build is not guaranteed until GitHub Actions completes.
