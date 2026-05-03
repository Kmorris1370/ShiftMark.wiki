- This page explains the Kotlin and Jetpack Compose concepts used throughout ShiftMark. It is written for developers who are new to Kotlin or Android development.
- Kotlin is the official language for Android development. It is more concise than Java, has built-in null safety, and has strong support for coroutines (async programming). ShiftMark uses Kotlin exclusively.

## Key Kotlin concepts in this project

### Data classes

```kotlin
data class Timestamp(
    val id: String = UUID.randomUUID().toString(),
    val time: String,
    var title: String = "",
    var notes: String = ""
)
```

A `data class` automatically generates `equals()`, `hashCode()`, `toString()`, and `copy()`. `val` means the field cannot be reassigned. `var` means it can. Default values mean you can create a `Timestamp` with just a `time` and the rest fills in automatically.

### Object (singleton)

```kotlin
object SecureStorage {
    fun savePin(context: Context, pin: String) { ... }
}
```

`object` creates a singleton — one instance that exists for the lifetime of the app. Used for `SecureStorage` and `Constants` because they have no per-instance state.

### Extension functions

```kotlin
fun String.isPinValid(): Boolean = this.length >= 4
```

Extension functions add methods to existing classes without modifying them. ShiftMark uses these sparingly but they appear in utility code.

### Coroutines

```kotlin
CoroutineScope(Dispatchers.IO).launch {
    val nodes = Wearable.getNodeClient(context).connectedNodes.await()
}
```

Coroutines are Kotlin's way of doing async work without blocking the UI thread. `Dispatchers.IO` runs the work on a background thread. `await()` suspends the coroutine until the async task completes — but does not block the thread. This is how ShiftMark sends messages to the phone without freezing the watch UI.

### Null safety

```kotlin
val title = intent?.getStringExtra("title") ?: "untitled"
```

`?` after a type means it can be null. `?.` is a safe call — if the object is null, the whole expression returns null instead of crashing. `?:` is the Elvis operator — if the left side is null, use the right side instead.

## Jetpack Compose concepts

### @Composable functions

```kotlin
@Composable
fun LoginScreen(onLoginSuccess: () -> Unit) { ... }
```

`@Composable` marks a function that draws UI. Compose is declarative — you describe what the UI should look like given the current state, and Compose handles the rendering. You do not manipulate views directly.

### State

```kotlin
var pin by remember { mutableStateOf("") }
```

`mutableStateOf` creates a state holder. When the value changes, any composable that reads it recomposes (redraws). `remember` keeps the value alive across recompositions. `by` delegates the getter/setter so you can write `pin = "1234"` instead of `pin.value = "1234"`.

### LaunchedEffect and DisposableEffect

```kotlin
LaunchedEffect(Unit) {
    voiceRecorder.start()
}

DisposableEffect(Unit) {
    onDispose {
        voiceRecorder.stop()
    }
}
```

`LaunchedEffect` runs a coroutine when the composable enters the screen. `DisposableEffect` runs cleanup code when the composable leaves the screen. Used in ShiftMark to start/stop voice recording and register/unregister broadcast receivers.

### ViewModel

```kotlin
class TimestampViewModel : ViewModel() {
    val timestamps = mutableStateListOf<Timestamp>()
}
```

A `ViewModel` survives configuration changes (like screen rotation). It holds the app's state and business logic, keeping it separate from the UI. In ShiftMark, `TimestampViewModel` is the bridge between the UI and `TimestampRepository`.

### Navigation

```kotlin
NavHost(navController = navController, startDestination = "login") {
    composable("login") { LoginScreen(...) }
    composable("timeline") { TimelineScreen(...) }
}
```

Jetpack Compose Navigation uses string routes. `navController.navigate("timeline")` pushes a new screen. `navController.popBackStack()` goes back. Arguments are passed in the route string: `"timestampDetail/{id}"`.

### Lambda callbacks

```kotlin
@Composable
fun LoginScreen(onLoginSuccess: () -> Unit) {
    Button(onClick = { onLoginSuccess() }) { ... }
}
```

`() -> Unit` is a function type — a lambda that takes no arguments and returns nothing. This is how ShiftMark passes navigation actions into screens without the screen knowing about the nav controller directly. The screen just calls `onLoginSuccess()` and the caller decides what happens.
