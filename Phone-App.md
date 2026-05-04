## Navigation

`MainActivity.kt` hosts the nav graph. On launch it checks whether a PIN has been set:

- **No PIN set** → `pinSetup` route → `PinSetupScreen`
- **PIN set** → `login` route → `LoginScreen`

After login, the user lands on `timeline`. All other routes branch from there.

```
pinSetup → timeline
login    → timeline
timeline → timestampDetail/{id}
         → settings
         → menu → autoDelete
         → manualEntry
         → manual
```

## Screens

### LoginScreen
PIN entry screen. Uses `SecureStorage.verifyPin` to authenticate. Shows an error state if the PIN is wrong. Dark background, red accent, password-obscured input field.
> 
<img width="250" height="500" alt="Screenshot_20260503_111955_ShiftMark" src="https://github.com/user-attachments/assets/49f6c2bb-61b1-4a3f-b0eb-3c5ae8150a96" />


### PinSetupScreen
First-launch PIN creation. Requires a minimum of 4 digits and a confirmation entry. Saves via `SecureStorage.savePin`. Includes a `PinInfoIcon` explaining the per-session PIN model.
> 
<img width="250" height="500" alt="Screenshot_20260504_001818_ShiftMark" src="https://github.com/user-attachments/assets/5fc0ba85-cc4e-455c-a563-5ce60156d5d2" />

### TimelineScreen

The main screen. Features:
- Live countdown header showing time until auto-delete
- `LazyColumn` of timestamp cards, newest first
- Inline notes editing per row
- Delete with undo snackbar
- Search by title or notes
- Filter dropdown: All / Has title / Has notes / No title or notes
- Floating `+` button for manual entry
- Hamburger menu navigation
> 
<img width="250" height="500" alt="Screenshot_20260503_111907_ShiftMark" src="https://github.com/user-attachments/assets/2d272b07-03a1-4699-b9e1-d93f2206207c" />


Registers two `BroadcastReceiver`s in a single `DisposableEffect`:
- `NEW_TIMESTAMP` — adds a timestamp from the watch
- `DELETE_ALL_TIMESTAMPS` — calls `viewModel.clearAll()`

### TimestampDetailScreen
Full edit view for a single timestamp. Fields: title, notes. Save writes to the repository. Delete shows a confirmation dialog with undo.
> 
<img width="250" height="500" alt="Screenshot_20260503_112625_ShiftMark" src="https://github.com/user-attachments/assets/23592570-5055-4ce4-b419-e95951209ea0" />

### ManualEntryScreen
Phone-side timestamp creation via a form. Time defaults to now. Useful when the watch battery is dead. Calls `viewModel.addManualTimestamp`.
> 
<img width="250" height="500" alt="Screenshot_20260503_113933_ShiftMark" src="https://github.com/user-attachments/assets/01056fc4-5ccc-40c8-b3c8-e646440cc7d4" />

### ManualScreen
FAQ accordion. Static content explaining each feature. Tapping a question expands the answer with `animateContentSize`.
> <img width="250" height="500" alt="Screenshot_20260503_111931_ShiftMark" src="https://github.com/user-attachments/assets/0b47725c-1610-4068-8d6f-9bba259c39ef" />

### MenuScreen
Sidebar with two actions:
- **Manual** → FAQ screen
- **Delete Data** → confirmation dialog → wipes all timestamps, resets PIN, navigates to `pinSetup`
> 
<img width="250" height="500" alt="Screenshot_20260503_111913_ShiftMark" src="https://github.com/user-attachments/assets/0a74f2eb-874e-4c2f-80aa-5021d05b811a" />

## ViewModel

`TimestampViewModel` wraps `TimestampRepository` for Compose. Holds a `mutableStateListOf<Timestamp>` that mirrors persisted state. Key methods:

| Method | Description |
|--------|-------------|
| `addTimestamp(time)` | Adds a new timestamp from the watch |
| `addManualTimestamp(time, title, notes)` | Adds a phone-side timestamp |
| `deleteTimestamp(ts)` | Removes and tracks for undo |
| `undoDelete()` | Restores last deleted timestamp |
| `updateTimestamp(id, title, notes)` | Edits an existing entry |
| `clearAll()` | Wipes all timestamps |
| `refreshFromRepo()` | Reloads state from persistent storage |

## Repository

`TimestampRepository` is the single source of truth. Stores a JSON array of timestamps in `SharedPreferences`. All methods are `synchronized` for thread safety.

Key design decision: SharedPreferences + JSON was chosen over Room because the dataset is tiny (one shift's worth of marks), wipes every 24 hours, and has no relational structure. Room's migration overhead is not justified here.
