Colosseum provides a powerful internationalization system that supports both static and dynamic languages, with automatic player locale detection and placeholder replacement.

## Basic Setup

### Initialize i18n Manager

Initialize the i18n manager in your plugin's `onEnable()`:

```kotlin
class MyPlugin : ColosseumPlugin() {
    override fun onEnable() {
        buildI18nManager {
            setDefaultLanguage("en")
            
            // Add languages (shown below)
        }
    }
}
```

## Static Languages

Static languages are loaded once and never change. They're perfect for translations bundled with your plugin.

### Loading from Map

```kotlin
buildI18nManager {
    setDefaultLanguage("en")
    
    addStaticLanguage("en", mapOf(
        "welcome" to "Welcome to the server!",
        "goodbye" to "See you later!",
        "error.permission" to "You don't have permission!",
        "error.player_only" to "This command can only be used by players!"
    ))
    
    addStaticLanguage("es", mapOf(
        "welcome" to "¡Bienvenido al servidor!",
        "goodbye" to "¡Hasta luego!",
        "error.permission" to "¡No tienes permiso!",
        "error.player_only" to "¡Este comando solo puede ser usado por jugadores!"
    ))
}
```

### Loading from JSON File

Create language files in your plugin's resources:

**resources/lang/en.json**:
```json
{
  "welcome": "Welcome to the server, {player}!",
  "goodbye": "Goodbye, {player}!",
  "join.broadcast": "{player} joined the game",
  "quit.broadcast": "{player} left the game",
  "error.permission": "You don't have permission to do that!",
  "command.give.success": "Gave {amount} {item} to {player}",
  "command.give.error": "Failed to give items to {player}"
}
```

Load the file in your plugin:

```kotlin
buildI18nManager {
    setDefaultLanguage("en")
    
    // Load from resources
    val enLang = loadLanguageFromResource("lang/en.json")
    val esLang = loadLanguageFromResource("lang/es.json")
    
    addStaticLanguage("en", enLang)
    addStaticLanguage("es", esLang)
}

private fun loadLanguageFromResource(path: String): Map<String, String> {
    val stream = getResource(path) ?: return emptyMap()
    val reader = InputStreamReader(stream)
    return ColosseumPlugin.GSON.fromJson(reader, 
        object : TypeToken<Map<String, String>>() {}.type
    )
}
```

## Dynamic Languages

Dynamic languages are loaded on-demand and can be refreshed at runtime. They're ideal for languages stored in databases or external files that can be updated without restarting.

### Basic Dynamic Language

```kotlin
buildI18nManager {
    setDefaultLanguage("en")
    
    // Static fallback
    addStaticLanguage("en", defaultEnglish)
    
    // Dynamic language from file
    addDynamicLanguage("en") {
        loadLanguageFromFile("plugins/MyPlugin/lang/en.json")
    }
    
    // Dynamic language from database
    addDynamicLanguage("es") {
        database.getLanguageMessages("es")
    }
}

private fun loadLanguageFromFile(path: String): Map<String, String> {
    val file = File(path)
    if (!file.exists()) return emptyMap()
    
    return ColosseumPlugin.GSON.fromJson(
        file.readText(),
        object : TypeToken<Map<String, String>>() {}.type
    )
}
```

### Invalidating Cache

When you update a dynamic language, invalidate the cache:

```kotlin
// After updating language file or database
plugin.i18nManager?.invalidateDynamicLanguages()
```

The language will be reloaded on next use.

## Sending Messages

### Extension Functions

Colosseum provides extension functions for easy message sending:

```kotlin
import me.spartacus04.colosseum.i18n.sendI18n
import me.spartacus04.colosseum.i18n.sendI18nError

// In event handler or command
player.sendI18nInfo("welcome")
player.sendI18nInfo("join.broadcast", "player" to player.name)

// Send error messages (formatted with error colors)
player.sendI18nError("error.permission")
player.sendI18nError("error.not_enough", "amount" to "5")
```

### CommandSender Messages

Works with any CommandSender:

```kotlin
// Player
player.sendI18nInfo("welcome")

// Console
console.sendI18nInfo("plugin.loaded")

// Command blocks
commandBlock.sendI18nInfo("action.executed")
```

### Manual Message Retrieval

```kotlin
val i18n = plugin.i18nManager

// Get message for specific language
val message = i18n?.get("en", "welcome")

// Get message with placeholders
val message = i18n?.get("en", "welcome", "player" to "Steve")

// Get message for player's locale
val player: Player = // ...
val message = i18n?.get(player, "welcome")
val messageWithPlaceholders = i18n?.get(player, "welcome", 
    "player" to player.name
)
```

## Placeholders

### Basic Placeholders

Use `{placeholder}` syntax in your messages:

```kotlin
addStaticLanguage("en", mapOf(
    "welcome" to "Welcome, {player}!",
    "give.success" to "Gave {amount} {item} to {target}"
))

// Usage
player.sendI18nInfo("welcome", "player" to player.name)
player.sendI18nInfo("give.success", 
    "amount" to "64",
    "item" to "DIAMOND",
    "target" to "Steve"
)
```

### Multiple Placeholders

```kotlin
addStaticLanguage("en", mapOf(
    "stats" to "{player} has {kills} kills and {deaths} deaths (K/D: {ratio})"
))

player.sendI18nInfo("stats",
    "player" to player.name,
    "kills" to kills.toString(),
    "deaths" to deaths.toString(),
    "ratio" to String.format("%.2f", kills.toDouble() / deaths)
)
```

### Color Codes

Use Minecraft color codes in your messages:

```kotlin
addStaticLanguage("en", mapOf(
    "welcome" to "&aWelcome, &b{player}&a!",
    "error" to "&c&lERROR: &r&c{message}",
    "success" to "&2✓ &a{message}"
))
```

Colors are automatically parsed when sent to players.

## Advanced Usage

### Player Locale Detection

The system automatically detects player locales:

```kotlin
// Automatically uses player's locale
player.sendI18nInfo("welcome")

// If player locale is "es_ES", it will:
// 1. Try "es_ES" language
// 2. Fall back to "es" language
// 3. Fall back to default language
```

### Forced Language

Override player locale for all players:

```kotlin
// Force all players to use English
plugin.i18nManager?.setForcedLanguage("en")

// Disable forced language (use player locales again)
plugin.i18nManager?.setForcedLanguage(null)
```

### Checking Language Availability

```kotlin
val i18n = plugin.i18nManager

if (i18n?.hasLanguage("fr") == true) {
    // French is available
}
```

### Language Priority

When getting a message, the system checks in this order:

1. **Cached dynamic language** (if available)
2. **Dynamic language** (loads and caches)
3. **Static language**
4. **Default language** (if key not found in requested language)

### Custom Message Formatting

```kotlin
import me.spartacus04.colosseum.i18n.formatI18n

// Format message with custom logic
val formatted = player.formatI18n("custom.message",
    "player" to player.name,
    "balance" to formatMoney(player.balance)
)
```