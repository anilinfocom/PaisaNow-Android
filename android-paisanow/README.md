# PaisaNow Android App

App name: PaisaNow  
Package: `com.paisanow.app`  
Type: lightweight Android WebView wrapper for the live backend at `https://paisanow.world`.

## Features

- Persistent WebView login session using Android cookies.
- Pull to refresh.
- Back button WebView navigation.
- Offline page.
- Camera/gallery file upload for profile, chat, posts, KYC and reels.
- GIF/image upload support in chat.
- Camera, microphone, location and notification permissions.
- WebRTC audio/video call permission bridge.
- Reels/video memory protection through website JS: one video plays at a time.
- Firebase Messaging service placeholder.

## Build APK

1. Open `android-paisanow` in Android Studio.
2. Let Gradle sync.
3. Optional for Firebase native push: add `app/google-services.json` from Firebase Console and apply the Google Services plugin if you want native token registration.
4. Build debug APK: `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
5. Build release AAB: `Build > Generate Signed Bundle / APK > Android App Bundle`.

CLI build:

```bash
gradle :app:assembleDebug
gradle :app:bundleRelease
```

Debug APK path after build:

`android-paisanow/app/build/outputs/apk/debug/app-debug.apk`

## Live Backend

This app does not create a separate database. It loads the live PaisaNow website and uses the same PHP/MySQL backend, sessions, uploads, wallet, chat, reels and admin settings.
