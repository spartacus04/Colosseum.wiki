Colosseum provides several utility features to simplify common plugin development tasks.

## Version Utilities

Colosseum includes powerful version detection and compatibility checking for Minecraft servers.

### Accessing Server Version

```kotlin
class MyPlugin : ColosseumPlugin() {
    override fun onEnable() {
        colosseumLogger.info("Server version: ${serverVersion}")
        colosseumLogger.info("Server type: ${serverVersion.branding}")
    }
}
```

### Version Properties

```kotlin
// Version information
val version = serverVersion.toString()        // "1.20.1"
val branding = serverVersion.branding         // "Paper version git-Paper-XXX"
val revision = serverVersion.revision         // net.minecraft.server revision

// Server type detection
val isPaper = serverVersion.isPaper           // true/false
val isSpigot = serverVersion.isSpigot         // true/false
val isFolia = serverVersion.isFolia           // true/false

// Version era
val isLegacy = serverVersion.isLegacy         // < 1.21.11
val isModern = serverVersion.isModern         // >= 26.1
```

### Version Comparison

```kotlin
// Compare versions
if (serverVersion >= "1.19") {
    colosseumLogger.info("Running on 1.19 or newer")
}

if (serverVersion < "1.16") {
    colosseumLogger.warn("Old version detected")
}

// Conditional features
if (serverVersion.isPaper) {
    // Use Paper-specific APIs
}
```

### Compatibility Annotations

Use annotations to automatically restrict features to specific versions:

```kotlin
@VersionCompatibilityMin("1.16")
class NetheriteCommand(plugin: ColosseumPlugin) : ColosseumCommand(plugin) {
    // Only registered on 1.16+
}

@VersionCompatibilityRange("1.13", "1.19")
class SpecificVersionFeature(plugin: ColosseumPlugin) : ColosseumCommand(plugin) {
    // Only works between 1.13 and 1.19
}
```

## Update Checker

Check for new releases on GitHub automatically.

### Basic Usage

```kotlin
class MyPlugin : ColosseumPlugin() {
    override fun onEnable() {
        checkForUpdates("owner/repository") { latestVersion ->
            if (latestVersion != description.version) {
                colosseumLogger.warn("Update available: $latestVersion")
                colosseumLogger.warn("Current version: ${description.version}")
                colosseumLogger.url("https://github.com/owner/repository/releases")
            } else {
                colosseumLogger.info("You are running the latest version!")
            }
        }
    }
}
```

### Comparing Versions

```kotlin
checkForUpdates("owner/repository") { latestVersion ->
    val current = SemVersion(description.version)
    val latest = SemVersion(latestVersion.removePrefix("v"))
    
    when {
        latest > current -> colosseumLogger.warn("Update available: $latestVersion")
        latest < current -> colosseumLogger.info("Running development version")
        else -> colosseumLogger.info("Up to date!")
    }
}
```

### Notify Players

```kotlin
@EventHandler
fun onAdminJoin(event: PlayerJoinEvent) {
    if (!event.player.hasPermission("myplugin.admin")) return
    
    checkForUpdates("owner/repository") { version ->
        if (version != plugin.description.version) {
            scheduler.runTaskLater(40L) {
                event.player.sendMessage("§eUpdate available: $version")
            }
        }
    }
}
```

## GSON Instance

Colosseum provides a singleton GSON instance pre-configured for plugin use.

### Basic Usage

```kotlin
import me.spartacus04.colosseum.ColosseumPlugin

// Serialize to JSON
val json = ColosseumPlugin.GSON.toJson(myObject)

// Deserialize from JSON
val obj = ColosseumPlugin.GSON.fromJson(json, MyClass::class.java)
```

### Configuration

The GSON instance is configured with:
- **Lenient strictness** - More forgiving parsing
- **Pretty printing** - Formatted output
- **Ready to use** - No setup required