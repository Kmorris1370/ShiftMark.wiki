## Galaxy Watch — no generic speech recognizer

`RecognizerIntent.ACTION_RECOGNIZE_SPEECH` has no handler on Samsung Galaxy Watches. Samsung does not ship Google Assistant on Galaxy Watches and Bixby is not interoperable with the standard Android speech intent.

**Workaround:** ShiftMark falls back to `RemoteInputIntentHelper` (Wear OS input picker), which exposes Samsung Keyboard's built-in mic dictation. This works but requires the watch screen to stay on while speaking.

## Watch screen sleep interrupts voice input

If the watch screen sleeps during voice input, the input picker is dismissed and the dictation is lost. The nurse must re-initiate voice input.

**Workaround:** enable "Stay awake while charging" in watch Developer Options during testing. No fix for production use — this is a Wear OS system behavior.

## Android 14+ implicit broadcast silently dropped

On API 34+, broadcasting an implicit `Intent` (no package set) to a runtime-registered `RECEIVER_NOT_EXPORTED` receiver is silently dropped. No error is thrown. The receiver simply never fires.

**Fix applied:** all internal broadcasts in ShiftMark call `intent.setPackage(packageName)` before sending. Any future broadcasts added to the codebase must do the same.

## WorkManager auto-delete is not exact

A 24-hour `WorkManager` delay can fire several minutes late on phones in Doze mode. The countdown UI shows the intended wipe time, not a guaranteed one.

**Workaround:** none. WorkManager is the correct tool for this job — the imprecision is an OS-level constraint. Do not rely on second-precision auto-delete for compliance purposes.

## Phone → watch sync not implemented

Edits made on the phone (title changes, deletions) are not propagated back to the watch. The watch's in-memory list diverges after any phone-side change.

**Status:** known gap, planned for future development.

## Watch list resets on process death

The watch's timestamp list is in-memory only. If the watch app's process is killed (low memory, restart), the list starts empty on relaunch. The phone retains all data.

**Status:** intentional design decision. The phone is the source of truth.

## PIN is weak by design

The PIN is 4+ digits with PBKDF2 hashing — sufficient for casual glance-protection, not real security. It is brute-forceable in seconds. It is not encrypted storage — it is a UI gate.

**Status:** intentional. The threat model is "someone picks up an unlocked phone," not "adversarial attacker with device access."

## Pipe character in titles breaks wire format

The wire format uses `|` as a field delimiter. A title containing `|` (e.g. "dose | 250mg") will break the parser on the phone side, causing the timestamp to be created with a malformed title or silently dropped.

**Workaround:** avoid `|` in titles. **Fix:** switch payload format to JSON — planned for future development.

## Stale APK causes ClassNotFoundException on watch

If the watch still has an APK from an earlier build (when the package namespace was different), it crash-loops on launch with `ClassNotFoundException`. Android Studio may report this as the watch "disconnecting" repeatedly.

**Fix:** uninstall the old APK from the watch (Settings → Apps → ShiftMark → Uninstall) and reinstall from Android Studio.

## Firebase App Distribution does not auto-install watch APK

Firebase App Distribution distributes the phone APK to testers via email link. It does not distribute or auto-install the Wear OS APK. Testers must sideload the watch APK manually via ADB.

**Workaround:** provide testers with the watch APK file and ADB installation instructions. For auto-watch-install, use Google Play Console internal testing.
