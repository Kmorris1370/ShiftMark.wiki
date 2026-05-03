## Requirements

| | Minimum |
|---|---|
| Android Studio | Hedgehog or newer |
| JDK | 11 |
| Phone SDK | API 26 (Android 8.0) |
| Watch SDK | Wear OS API 30 (Wear OS 4) |
| Physical watch | Samsung Galaxy Watch (Wear OS 4+) paired via Galaxy Wearable |

## Installing Android Studio

1. Download from [https://developer.android.com/studio](https://developer.android.com/studio)
2. During setup check: Android SDK, Android Virtual Device, Wear OS system image

## SDK setup

1. **Tools → SDK Manager → SDK Platforms**
2. Check **Show Package Details**
3. Under Android 16.0 ("Baklava"), select **Wear OS 6.0 ARM 64 v8a System Image (signed)**
4. Click **Apply**

## Creating emulators

**Phone emulator:**
1. Tools → Device Manager → Create Device
2. Phone → Pixel 6 → API 33+

**Wear OS emulator:**
1. Tools → Device Manager → Create Device
2. Wear OS → Wear OS Large Round → Wear OS 6.0

## Cloning and opening the project

```bash
git clone https://github.com/Kmorris1370/ShiftMark.git
```

Open Android Studio → Open → select the `ShiftMark` folder. Wait for Gradle sync to complete.

## Running the apps

**From Android Studio:**
1. Select `app` module + phone device → ▶ (phone app)
2. Select `wear` module + watch device → ▶ (watch app)

**From command line:**
```bash
./gradlew :app:installDebug
./gradlew :wear:installDebug
```

## Connecting a real Samsung watch via ADB

1. On the watch: Settings → Developer Options → Wireless Debugging → Pair device with pairing code
2. Note the IP address, port, and pairing code
3. On your computer:
```bash
cd C:\Users\<you>\AppData\Local\Android\Sdk\platform-tools
adb pair <IP>:<PORT>
# enter pairing code when prompted
adb connect <IP>:5555
```
4. The watch now appears in Android Studio's device selector

## Dependencies (phone module)

```kotlin
implementation("androidx.compose.ui:ui:1.6.0")
implementation("androidx.compose.material3:material3:1.2.0")
implementation("androidx.activity:activity-compose:1.8.2")
implementation("androidx.navigation:navigation-compose:2.7.6")
implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
implementation("com.google.android.gms:play-services-wearable:18.1.0")
implementation("androidx.security:security-crypto:1.1.0-alpha06")
implementation("androidx.work:work-runtime-ktx:2.9.0")
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-play-services:1.7.3")
```

## Dependencies (wear module)

```kotlin
implementation("androidx.wear.compose:compose-material:1.3.0")
implementation("androidx.wear.compose:compose-foundation:1.3.0")
implementation("com.google.android.gms:play-services-wearable:18.1.0")
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-play-services:1.7.3")
implementation("androidx.wear:wear-input:1.2.0")