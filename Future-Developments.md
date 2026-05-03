## High priority

### Phone → watch sync
Currently edits made on the phone do not propagate back to the watch. The watch displays an in-memory list that diverges from the phone after any phone-side edit or delete. A future implementation would add a `/timestamp/sync` path that the phone sends on reconnect, replacing the watch's in-memory list with the current phone state.

### Export / share
When auto-delete fires, the data is gone permanently. For real-world use, nurses need a way to export their shift's timestamps before the wipe. Proposed: a **Share** button on the Timeline that generates a plain-text or CSV summary and opens the Android share sheet.

### Watch persistence
The watch list resets when the watch app's process is killed. A lightweight persistence layer (e.g. `DataStore`) on the watch would allow the history view to survive restarts and show the same list as the phone.

### Pipe character escaping
The wire format uses `|` as a delimiter. A title containing `|` breaks the parser on the phone. Fix: switch the payload format to JSON, or escape pipe characters before sending.

## Medium priority

### Per-entry auto-delete
Currently the 24h timer is session-wide — everything wipes at once. A future option could allow per-entry expiry (e.g. delete individual marks 24h after they were created) for nurses who need finer control.

### Wearable complications
A Wear OS complication could show the current mark count or time until auto-delete on any watch face, allowing nurses to glance at their count without opening the app.

### PIN strength options
The current PIN is 4+ digits — intentionally weak glance-protection. A future settings option could allow a longer PIN or biometric authentication (fingerprint) for nurses who want stronger security.

### Dark/light theme toggle
ShiftMark is dark-only. A light theme option could be useful for bright clinical environments. The color constants in `LoginScreen.kt` are centralized so a theme toggle would be straightforward to implement with Material 3's `MaterialTheme`.

### Celsius / Fahrenheit converter
Listed in the original project spec as a future development item. A utility screen accessible from the menu could provide quick unit conversion for clinical reference.

### Timer feature
Also listed in the original project spec. A nurse could set a named timer (e.g. "IV bag — 4 hours") and receive a watch vibration and phone notification when it expires.

## Low priority / ideas

- **Haptic patterns** — different vibration patterns for different timestamp types (silent mark vs. titled mark vs. timer expiry)
- **Watch history scroll** — currently the watch shows the most recent mark only; a scrollable history would allow quick review without opening the phone
- **Firebase App Distribution** — for distributing test builds to other nurses without requiring Play Store access
- **Android Auto support** — for nurses in transport roles who may need to log timestamps while in a vehicle
