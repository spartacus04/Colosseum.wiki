# Logging

Colosseum provides an enhanced logging system with colored console output, message formatting, and debug mode support.

## Basic Logging

### Accessing the Logger

The logger is available as a property in `ColosseumPlugin`:

```kotlin
class MyPlugin : ColosseumPlugin() {
    override fun onEnable() {
        colosseumLogger.info("Plugin enabled!")
    }
}
```

### Simple Logging

```kotlin
colosseumLogger.info("This is an information message")
colosseumLogger.warn("This is a warning")
colosseumLogger.error("This is an error")
colosseumLogger.confirm("This is a success message")
```

## Log Levels

### Info

Standard information messages:

```kotlin
colosseumLogger.info("Loading configuration...")
colosseumLogger.info("Registered 5 commands")
colosseumLogger.info("Connected to database")
```

**Console Output**: Plain white text with plugin prefix

### Confirm

Success or confirmation messages:

```kotlin
colosseumLogger.confirm("Plugin enabled successfully!")
colosseumLogger.confirm("Configuration saved")
colosseumLogger.confirm("Database connection established")
```

**Console Output**: Green text with checkmark or success indicator

### Warn

Warning messages for non-critical issues:

```kotlin
colosseumLogger.warn("Configuration file not found, using defaults")
colosseumLogger.warn("Player data migration needed")
colosseumLogger.warn("API rate limit approaching")
```

**Console Output**: Yellow text with warning indicator

### Error

Error messages for critical issues:

```kotlin
colosseumLogger.error("Failed to connect to database")
colosseumLogger.error("Could not load configuration file")
colosseumLogger.error("Missing required dependency")
```

**Console Output**: Red text with error indicator

### Debug

Debug messages (only shown in development builds):

```kotlin
colosseumLogger.debug("Processing player: ${player.name}")
colosseumLogger.debug("Cache size: ${cache.size}")
colosseumLogger.debug("Query took ${duration}ms")
```

**Console Output**: Only shown when version contains "dev"

### URL

Special formatting for URLs:

```kotlin
colosseumLogger.url("https://github.com/spartacus04/Colosseum")
colosseumLogger.url("https://example.com/documentation")
```

**Console Output**: Clickable link in supporting consoles

## Message Formatting

### Automatic Prefix

All log messages automatically include your plugin prefix:

```kotlin
// plugin.yml
name: MyPlugin
prefix: MP

// Code
colosseumLogger.info("Server started")

// Output: [MP] Server started
```

### Custom Formatting

Use the `messageFormatter` for custom message formatting:

```kotlin
// Access message formatter
val formatter = messageFormatter

// Format different types of messages
val info = formatter.info("Information message")
val warn = formatter.warn("Warning message")
val error = formatter.error("Error message")
val confirm = formatter.confirm("Success message")
val url = formatter.url("https://example.com")

// Send to players or console
player.sendMessage(info)
Bukkit.getConsoleSender().sendMessage(warn)
```

### Extension Functions

Send formatted messages directly to CommandSender:

```kotlin
import me.spartacus04.colosseum.logging.*

// In command or listener
player.sendInfo("This is information")
player.sendWarn("This is a warning")
player.sendError("This is an error")
player.sendConfirm("This is a success")
player.sendUrl("https://example.com")
```

## Debug Mode

### Automatic Detection

Debug mode is automatically enabled when your version contains "dev":

```kotlin
// In plugin.yml or build.gradle.kts
version: "1.0.0-dev" // Debug enabled
version: "1.0.0"     // Debug disabled
```

### Debug Logging

```kotlin
colosseumLogger.debug("This only appears in dev builds")
colosseumLogger.debug("Player data: $data")
colosseumLogger.debug("Cache hit rate: ${hitRate}%")
```

### Manual Debug Check

```kotlin
// Check if debug is enabled
private val isDebug = description.version.contains("dev")

if (isDebug) {
    // Additional debug operations
    logDetailedInformation()
}
```