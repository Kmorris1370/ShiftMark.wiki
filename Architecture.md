## Overview

ShiftMark is split into two Android modules that are installed as a matched pair on a phone and watch. They communicate exclusively through the **Google Play Services Wearable Data Layer**, which rides on Bluetooth but is managed entirely by the operating system.


<img width="470" height="500" alt="gh" src="https://github.com/user-attachments/assets/eae2018d-4448-4974-9170-3b49864d7450" />

---

## Module Structure 

```
ShiftMark/
├── app/                                        ← Phone module
│   └── src/main/java/com/example/shiftmark/
│       ├── MainActivity.kt                     ← Nav graph; decides PIN setup vs. login at launch
│       ├── Constants.kt                        ← Shared wire-format path strings (/timestamp etc.)
│       ├── Timestamp.kt                        ← Data class holding id, time, title, and notes
│       ├── TimestampRepository.kt              ← Single source of truth; reads/writes JSON to SharedPreferences
│       ├── TimestampViewModel.kt               ← Compose-friendly wrapper around the repo; holds UI state
│       ├── TimestampListenerService.kt         ← WearableListenerService; receives messages from the watch
│       ├── SecureStorage.kt                    ← PBKDF2 PIN hashing and EncryptedSharedPreferences access
│       ├── AutoDeleteManager.kt               ← Records first-mark time; schedules and cancels the 24h WorkManager job
│       ├── DeleteWorker.kt                     ← WorkManager job that wipes all data and broadcasts DELETE_ALL_TIMESTAMPS
│       ├── PinSetupScreen.kt                   ← First-launch PIN creation screen
│       └── ui/
│           ├── TimelineScreen.kt               ← Main screen; countdown header, timestamp list, search, filter, FAB
│           ├── TimestampDetailScreen.kt        ← Full edit view for a single timestamp's title and notes
│           ├── ManualEntryScreen.kt            ← Phone-side form for manually adding a timestamp (+ button)
│           ├── ManualScreen.kt                 ← FAQ accordion; static help content for users
│           ├── MenuScreen.kt                   ← Sidebar with Manual and Delete Data actions
│           ├── LoginScreen.kt                  ← PIN entry screen; also defines shared color constants
│           └── PinInfoIcon.kt                  ← Reusable ⓘ icon component explaining the per-session PIN model
│
└── wear/                                       ← Watch module
    └── src/main/java/com/example/wear/shiftmark/
        ├── MainActivity.kt                     ← Trivial ComponentActivity host; sets WatchHomeScreen as content
        ├── Constants.kt                        ← Same wire-format path strings as the phone module
        └── ui/WatchHomeScreen.kt               ← Entire watch UI; Mark button, voice input, history list, sync helpers
```
---

## Sync Flow 
<img width="597" height="624" alt="Shiftmark-Page-2 drawio" src="https://github.com/user-attachments/assets/a1541b9b-756e-459b-b41a-b2bb4fffe13f" />

