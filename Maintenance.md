## Development builds (sideloading)

During development, apps are installed directly from Android Studio or via Gradle:

```bash
./gradlew :app:installDebug
./gradlew :wear:installDebug
```

Both commands require the target devices to be connected (USB or ADB over Wi-Fi) and have USB/wireless debugging enabled.

> Both apps must be signed with the same debug keystore (Android Studio's default) for Wear OS to recognize them as a pair. Installing from the same machine satisfies this automatically.

## Connecting devices for deployment

### Phone
1. Enable USB debugging: Settings → Developer Options → USB Debugging
2. Connect via USB or enable Wireless Debugging and connect via ADB

### Samsung Galaxy Watch
1. Enable developer mode: Settings → About Watch → Software Information → tap Software Version 7 times
2. Enable ADB Debugging and Wireless Debugging in Developer Options
3. Pair via ADB:
```bash
adb pair <IP>:<PORT>
adb connect <IP>:5555
```

## Firebase Crashlytics (optional)

ShiftMark has Firebase dependencies wired up but disabled by default.

To enable:
1. Create a Firebase project at [https://console.firebase.google.com](https://console.firebase.google.com)
2. Register an Android app with package `com.example.shiftmark`
3. Download `google-services.json` and place it in both `app/` and `wear/` directories
4. Run `./gradlew sync`

> `google-services.json` is in `.gitignore` and must not be committed to a public repo.

Crashlytics will then automatically capture and report crashes from production builds.

## Google Play Store distribution

ShiftMark has not been published to the Play Store. For internal testing or distribution:

**Option 1 — Firebase App Distribution (free)**
- Distributes the phone APK to testers via email link
- Does not auto-install the watch APK — testers must sideload the watch app manually

**Option 2 — Google Play Console internal testing ($25 one-time)**
- Distributes both phone and watch APKs
- Auto-installs the watch APK on paired devices
- Required for production release

## Building a release APK

1. In Android Studio: Build → Generate Signed Bundle / APK
2. Create or select a keystore
3. Select **APK** for sideloading or **Android App Bundle** for Play Store
4. Build both `app` and `wear` modules

> Keep your release keystore safe. If it is lost, you cannot update the app on the Play Store.

## Maintenance tasks

### Updating dependencies
Dependencies are declared in `app/build.gradle.kts` and `wear/build.gradle.kts`. Check for updates periodically:
- Jetpack Compose releases: [https://developer.android.com/jetpack/compose/releases](https://developer.android.com/jetpack/compose/releases)
- Play Services Wearable: check Google Maven

### Handling Android version updates
ShiftMark targets API 36. When new Android versions release:
- Test on the new emulator image
- Pay particular attention to broadcast delivery changes (Android 14+ already broke implicit broadcasts — future versions may add more restrictions)
- Check WorkManager behavior in new Doze/battery optimization modes

### Monitoring crashes
If Firebase Crashlytics is enabled, monitor the Firebase console after any deployment. Key things to watch:
- `ClassNotFoundException` — usually a package name or manifest mismatch
- `WearableListenerService` binding failures — usually a GMS version issue
- `EncryptedSharedPreferences` decryption failures — usually caused by reinstalling without clearing data

### Clearing app data during development
If the PIN becomes unknown or data gets into a bad state during development:
- Phone: Settings → Apps → ShiftMark → Storage → Clear Data
- Watch: Settings → Apps → ShiftMark → Clear Data

This resets the app completely to first-launch state.