## How it works

ShiftMark does not use raw Bluetooth APIs. It uses the **Google Play Services Wearable Data Layer**, a higher-level messaging system that runs on top of Bluetooth but is managed entirely by the operating system. The app does not need to handle pairing, connection state, or reconnection — Play Services handles all of that.

## Key classes

| Class | Module | Role |
|-------|--------|------|
| `MessageClient` | Both | Sends/receives messages on named paths |
| `NodeClient` | Watch | Gets the list of connected phone nodes |
| `WearableListenerService` | Phone | Background service that receives messages |

## Watch side — sending

```kotlin
val nodes = Wearable.getNodeClient(context).connectedNodes.await()
nodes.forEach { node ->
    Wearable.getMessageClient(context)
        .sendMessage(node.id, "/timestamp", payload.toByteArray())
        .await()
}
```

`connectedNodes` returns the list of paired and connected phones. For ShiftMark there is always exactly one. If zero nodes are returned, the watch is not connected to the phone — the message is dropped silently (no retry is implemented).

## Phone side — receiving

`TimestampListenerService` extends `WearableListenerService`. The system binds to it automatically when a message arrives on a matched path. No foreground service or manual registration is needed.

```kotlin
override fun onMessageReceived(messageEvent: MessageEvent) {
    when (messageEvent.path) {
        "/timestamp" -> handleCreate(String(messageEvent.data))
        "/timestamp/update" -> handleUpdate(String(messageEvent.data))
        "/timestamp/delete" -> handleDelete(String(messageEvent.data))
    }
}
```

## Manifest registration

The service must be declared in `app/AndroidManifest.xml` with the correct intent filter:

```xml
<service
    android:name=".TimestampListenerService"
    android:exported="true">
    <intent-filter>
        <action android:name="com.google.android.gms.wearable.MESSAGE_RECEIVED" />
        <data
            android:host="*"
            android:pathPrefix="/timestamp"
            android:scheme="wear" />
    </intent-filter>
</service>
```

## ApplicationId parity

Both modules must have `applicationId = "com.example.shiftmark"`. Wear OS matches a phone app with its watch counterpart by application ID. Different IDs = no message delivery, no error.

## Debugging sync

Use these logcat tags on both devices simultaneously:

```bash
adb -s <phone_serial> logcat -s ShiftMark:D
adb -s <watch_serial> logcat -s ShiftMark:D
```

Watch for:
- Watch: `send: connected nodes=1` and `send: sent to ... msgId=...`
- Phone: `recv: path=/timestamp` and `recv: persisted ...`

If the watch sends but the phone never receives, check:
1. ApplicationId parity in both `build.gradle.kts` files
2. Manifest `pathPrefix` matches the path being sent
3. Both apps were installed from the same machine (same debug signing key)