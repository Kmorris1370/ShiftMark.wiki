## PIN storage

ShiftMark uses a 4-digit PIN as glance-protection — it prevents someone from casually reading shift notes on an unlocked phone. It is not a security system. The PIN is intentionally weak and brute-forceable in seconds.

### How the PIN is stored

`SecureStorage.kt` uses PBKDF2WithHmacSHA256 with:
- 16-byte random salt generated on PIN creation
- 100,000 iterations
- Stored in `EncryptedSharedPreferences` (AES256-GCM encrypted at rest)

Verification uses constant-time comparison to prevent timing attacks.

### EncryptedSharedPreferences

The `MasterKey` and `EncryptedSharedPreferences` instance are cached in a thread-safe lazy holder. Rebuilding the `MasterKey` on every access is inefficient and can cause decryption failures.

### Backup exclusion

`android:allowBackup="true"` is set, but the secure prefs file and timestamps prefs file are explicitly excluded in `backup_rules.xml` and `data_extraction_rules.xml`. The master key does not follow the backup, so backed-up data would be unreadable anyway — but explicit exclusion is safer.

## PIN reset behavior

The PIN is tied to a session, not an account. When data is wiped (auto or manual), the PIN is cleared too. On next launch, the user goes through PIN setup again. This is intentional: the PIN seals a single shift's notes. Once those notes are gone, there is nothing to protect.

## Auto-delete

### How it works

`AutoDeleteManager` records the time of the first mark in plain `SharedPreferences`. It schedules a `OneTimeWorkRequest` via `WorkManager` to fire 24 hours later. `DeleteWorker` runs even if the app is closed or the process is dead.

### What the worker does

1. Calls `TimestampRepository.clearAll()` — wipes persisted data and calls `AutoDeleteManager.endSession()` which cancels any pending work
2. Sends `Intent("DELETE_ALL_TIMESTAMPS").setPackage(packageName)` — refreshes the UI if it is open

### Precision caveat

WorkManager's 24-hour delay is not exact. On phones in Doze mode it can fire several minutes late. The countdown UI shows the intended wipe time, not a guaranteed one. Do not rely on this for compliance — it is a UX feature.

### Manual wipe

Menu → Delete Data → confirm. Calls `TimestampRepository.clearAll()` directly, then navigates to `pinSetup`. Same effect as auto-delete.