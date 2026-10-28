Welcome to the Colosseum framework documentation! This framework is designed to simplify plugin development for Spigot, Paper, and Folia servers.

Before starting to work with Colosseum check out the [core concepts](Core-Concepts).

## Features

Colosseum provides the following features to streamline plugin development:

* **[Command Handling](Command-Handling)** - Advanced command system with automatic argument parsing and tab completion
* **[Event Handling](Event-handling)** - Simplified event listener registration with version compatibility
* **[Configuration Management](Config-Management)** - Annotation-based configuration handling
* **[Internationalization (i18n)](Internationalization-(i18n))** - Multi-language support with static and dynamic language loading
* **[GUI System](GUI-System)** - GUI System with synchronization for multiple players
* **[Logging](Logging)** - Enhanced logging with formatted messages and debug mode
* **[Scheduler](Scheduler)** - Universal task scheduler supporting Spigot, Paper, and Folia
* **[Version Utilities](Utilities)** - Minecraft version detection and compatibility checking
* **[Update Checker](Utilities)** - Built-in GitHub release version checking
* **[Singleton GSON Instance](Utilities)** - Pre-configured GSON instance for JSON operations

## API Reference

## Quick Example

```kotlin
class MyPlugin : ColosseumPlugin() {
    override fun onEnable() {
        // Initialize i18n
        buildI18nManager {
            setDefaultLanguage("en")
            addStaticLanguage("en", mapOf(
                "welcome" to "Welcome to the server, %player%!",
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