This module handle serialization and deserialization in the app.
On Android, `kotlinx-serialization` is used, whereas on Desktop, `gson` is used. The choice has been made to separate the way the serialization/deserialization is done on bot platform because `kotlinx-serialization` does not work on Desktop with proguard. So, for now, this is the solution that is used to ensure that serialization and deserialization works on Desktop.

> This is a temporary solution and hopefully I will be able to make `kotlinx-serialization` works with proguard on Desktop.

The app exposes a `SerializationUtils` class: 
```kt
expect object SerializationUtils {
    inline fun <reified T> deserialize(json: String): T
    inline fun <reified T> serialize(obj: T): String
}
```
Two implementation of it are then built for Android and Desktop.