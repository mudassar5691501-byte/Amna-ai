# Amna AI — Android starter project

A complete Android Studio starter project with:
- Amna AI branded chat UI
- Urdu and English text input
- Microphone button using Android speech recognition
- Text-to-speech reply playback (uses the device's installed voice)
- Offline sample replies

## Build an APK
1. Install Android Studio on a computer.
2. Open this project folder in Android Studio.
3. Wait for Gradle sync and install any SDK components it requests.
4. Run on an Android phone or emulator.
5. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
6. The debug APK is usually at `app/build/outputs/apk/debug/app-debug.apk`.

## Important limitations
This is a working starter/demo, not yet a live generative AI assistant. Real AI answers require a secure backend service. Never embed an AI API key in the Android app. Keep it server-side. Speech recognition depends on a compatible speech service installed on the phone and support for the selected language.
