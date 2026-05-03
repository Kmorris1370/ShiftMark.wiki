## Design language

ShiftMark uses a **dark base with deep red accents**. The palette was chosen to:
- Reduce eye strain in low-light clinical environments
- Use red as a meaningful signal color (urgency, medical context)
- Maintain strong contrast for quick glanceability

## Color palette

| Name | Hex | Usage |
|------|-----|-------|
| `DarkBackground` | `#121212` | Screen backgrounds |
| `ShiftMarkRed` | `#8B0000` | Primary accent — buttons, titles, icons |
| `LightRed` | `#CF6679` | Error states, warnings |
| `CardBackground` | `#1E1E1E` | Timestamp cards |
| `TopBarBackground` | `#1C1C1C` | App bar background |
| `DividerColor` | `#2C2C2C` | Dividers, separators |
| `WatchRed` | `#8B0000` | Watch MARK button (same red) |

## Color definitions

Colors are defined at the top of `LoginScreen.kt` and shared across all screens via top-level `val` declarations:

```kotlin
val DarkBackground = Color(0xFF121212)
val ShiftMarkRed = Color(0xFF8B0000)
val LightRed = Color(0xFFCF6679)
```

> If you want to change the color scheme globally, update these three values in `LoginScreen.kt`.

## Typography

ShiftMark uses the default Material 3 typography with custom sizes applied per component. Key size decisions:

| Element | Size | Reason |
|---------|------|--------|
| App title | 32sp (phone) / 14sp (watch) | Large on phone, compact on watch |
| Timestamp time | 16sp | Easy to scan in a list |
| Notes/subtitle | 12–13sp | Secondary, doesn't compete |
| Watch MARK label | 12sp | Fits the circular button |

## Component styling

### Buttons
All primary buttons use `containerColor = ShiftMarkRed` with white text. Destructive actions (Delete Data, Delete Account) use `Color(0xFF3A0000)` — a darker, muted red.

### Text fields
All `OutlinedTextField` components use:
- `focusedBorderColor = ShiftMarkRed`
- `unfocusedBorderColor = Color.Gray`
- `focusedTextColor = Color.White`
- `cursorColor = ShiftMarkRed`

### Cards
Timestamp cards use `containerColor = Color(0xFF1E1E1E)` — slightly lighter than the background so they visually separate without harsh borders.

### TopAppBar
All app bars use `containerColor = Color(0xFF1C1C1C)` — just slightly lighter than the background.

## App icon

The launcher icon is a circular clock face with a red ECG heartbeat line running through the middle. Dark background (`#121212`) with a red (`#8B0000`) pulse line. Generated as an adaptive icon via Android Studio's Image Asset tool and stored in `res/mipmap-*` folders.
> 
<img width="400" height="400" alt="app_icon" src="https://github.com/user-attachments/assets/324254a4-4699-446f-bc17-0c89ca22c986" />


## Watch theme

The watch follows the same red/black palette. The `Scaffold` uses the default Wear OS dark background. `TimeText()` at the top uses the system time display. All custom elements use `Color.Black` backgrounds and `WatchRed` accents.