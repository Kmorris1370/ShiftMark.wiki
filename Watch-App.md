## Overview

The entire watch UI lives in a single file: `WatchHomeScreen.kt`. The watch is intentionally simple — it records marks and syncs them to the phone. The phone is the source of truth.

## WatchHomeScreen layout

<img width="200" height="200" alt="Screenshot_20260503_112407_shiftmark" src="https://github.com/user-attachments/assets/ee1ec7fa-87ae-42ba-a29e-e2fe3fd58ef2" />



## Mark button

Tapping **MARK**:
1. Gets the current time in `HH:mm` format
2. Generates a UUID for the entry
3. Adds to the in-memory list
4. Sets `lastTimestamp` and shows it above the button
5. Vibrates for 200ms to confirm
6. Calls `sendTimestampToPhone`

## Voice input

Long-pressing **MARK** opens voice input:

1. First tries `RecognizerIntent.ACTION_RECOGNIZE_SPEECH` — works on Pixel Watch and Wear OS devices with Google Assistant
2. On `ActivityNotFoundException` (Galaxy Watch), falls back to `RemoteInputIntentHelper` — launches the Wear OS input picker, which exposes Samsung Keyboard's built-in mic dictation
3. The spoken title is attached to the timestamp and synced to the phone

<img width="200" height="200" alt="Screenshot_20260503_112540_Speech Recognition and Synthesis from Google" src="https://github.com/user-attachments/assets/bd21ea91-33ed-430c-9237-b0ff97dfe1fe" />


> **Galaxy Watch note:** `RecognizerIntent` has no handler on Samsung Galaxy Watches. Samsung reserves the speech pathway for Bixby. The `RemoteInputIntentHelper` fallback is the only reliable voice path on these devices.

## Vibration

`vibrate(context)` uses `VibrationEffect.createOneShot(200ms)`. Uses `VibratorManager` on API 31+ and falls back to the deprecated `Vibrator` service on older APIs.

## In-memory data

The watch list is `mutableStateListOf<WatchEntry>` — in-memory only. When the watch app's process is killed, the list starts empty on relaunch. The phone keeps everything. This is intentional: the watch is a capture device, the phone is the archive.

## Sending to the phone

Three helpers send messages over the Wearable Data Layer:

| Function | Path | Payload |
|----------|------|---------|
| `sendCreateToPhone` | `/timestamp` | `id\|time\|title` |
| `sendTitleUpdate` | `/timestamp/update` | `id\|title` |
| `sendDelete` | `/timestamp/delete` | `id` |

Each uses `CoroutineScope(Dispatchers.IO)` with `kotlinx-coroutines-play-services` to `await()` the async Play Services tasks.