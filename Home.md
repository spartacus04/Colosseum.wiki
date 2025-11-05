# Colosseum API Documentation

Welcome to the Colosseum API documentation! This API is designed to simplify plugin development for Spigot, Paper, and Folia servers.

## Features

Colosseum provides the following features to streamline plugin development:

* **[Command Handling](command-handling.md)** - Advanced command system with automatic argument parsing and tab completion
* **[Event Handling](event-handling.md)** - Simplified event listener registration with version compatibility
* **[Configuration Management](configuration.md)** - Annotation-based configuration handling
* **[Internationalization (i18n)](i18n.md)** - Multi-language support with static and dynamic language loading
* **[Logging](logging.md)** - Enhanced logging with formatted messages and debug mode
* **[Scheduler](scheduler.md)** - Universal task scheduler supporting Spigot, Paper, and Folia
* **[Version Utilities](version-utilities.md)** - Minecraft version detection and compatibility checking
* **[Update Checker](update-checker.md)** - Built-in GitHub release version checking
* **Singleton GSON Instance** - Pre-configured GSON instance for JSON operations

## API Reference

### Core Components

* [ColosseumPlugin](api/ColosseumPlugin.md) - Main plugin class
* [Command System](api/commands.md) - Command handling classes and interfaces
* [Scheduler](api/scheduler.md) - Task scheduling interfaces
* [I18n Manager](api/i18n.md) - Internationalization system
* [Listeners](api/listeners.md) - Event handling system
* [Version System](api/version.md) - Version compatibility utilities

## Quick Example

```kotlin
class MyPlugin : ColosseumPlugin() {
    override fun onEnable() {
        // Initialize i18n
        buildI18nManager {
            setDefaultLanguage("en")
            addStaticLanguage("en", mapOf(
                "welcome" to "Welcome to the server, {player}!",
                "error.permission" to "You don't have permission!"
            ))
        }

        // Register commands
        registerCommands {
            addCommand(MyCommand::class.java)
            registerMainCommand("myplugin")
        }

        // Register listeners
        MyListener(this).register()

        // Check for updates
        checkForUpdates("owner/repo") { version ->
            colosseumLogger.info("Latest version: $version")
        }
    }
}
```

## Installation

### Gradle (Kotlin DSL)

```kotlin
repositories {
    maven { url = uri("https://jitpack.io") }
}

dependencies {
    implementation("com.github.spartacus04:Colosseum:VERSION")
}
```

### Gradle (Groovy)

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.spartacus04:Colosseum:VERSION'
}
```

## Support

The API Documentation can be found [here](https://spartacus04.github.io/Colosseum/)!

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues on the GitHub repository.