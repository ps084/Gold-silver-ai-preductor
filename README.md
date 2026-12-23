# Metal AI Predictor — Android app project

This Android Studio project wraps the supplied Metal AI Predictor V2 website in a native Android WebView. The dashboard is bundled locally, so the core CSV analysis screen can open without a network connection. CSV selection is handled by the Android file picker.

## Build an APK

1. Install Android Studio on a computer.
2. Open this folder (`MetalAIPredictorAndroid`) in Android Studio.
3. Allow Gradle sync and install Android SDK Platform 35 if prompted.
4. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio will show the generated APK location (normally `app/build/outputs/apk/debug/app-debug.apk`).
6. Transfer that APK to the Android phone and install it. Android may ask you to allow installation from that file app.

## Important

- This is an offline app wrapper around the existing CSV-analysis website, not a live market-data service.
- It does not connect to Groww, MCX, a broker, or execute orders.
- Demo data is illustrative only. The indicators are technical calculations, not guaranteed predictions.
- A signed release APK for Play Store distribution should be created separately in Android Studio.
