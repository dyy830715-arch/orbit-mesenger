# Orbit Messenger Android wrapper

This project packages the existing `index.html` in a simple Android WebView app. The HTML remains the main app UI and can continue to be edited independently.

## Build APK on GitHub (no Android Studio needed locally)
1. Create a new GitHub repository.
2. Upload the contents of this folder to the repository (keep the folder structure).
3. Open **Actions** and run **Build Orbit Messenger APK** (or push a commit to `main`).
4. Open the completed workflow run and download the `Orbit-Messenger-APK` artifact.
5. Unzip the artifact; install `app-debug.apk` on Android.

## Updating the messenger
Replace only `app/src/main/assets/index.html` with the revised HTML, commit/push it, and GitHub Actions will build a new APK. Keep the Android wrapper files unchanged unless Android functionality itself needs modification.

## Important notes
- This is an initial WebView APK wrapper, not yet a Play Store-signed release.
- It keeps the existing Supabase-backed HTML app and local WebView storage.
- Push notifications when the app is fully closed are NOT implemented in this initial build; they require Firebase Cloud Messaging and a server-side push sender/native integration.
- Test sign-in, chat, image/file uploads, downloads and links on the target phone. Some browser-specific features may need follow-up adjustments in WebView.
