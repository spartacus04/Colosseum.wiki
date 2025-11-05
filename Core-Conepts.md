# Core Concepts

This guide covers the core concepts and design principles of the Colosseum API.

## Architecture Overview

### Component Structure

Colosseum is organized into several main components:

```
ColosseumPlugin (Main Entry Point)
├── Scheduler (Task Management)
├── Logger (Logging System)
├── Message Formatter (Message Formatting)
├── Server Version (Version Detection)
├── Command Registrant (Command System)
├── I18n Manager (Internationalization)
└── GSON Instance (JSON Serialization)
```

### Extending ColosseumPlugin

Your plugin extends `ColosseumPlugin` instead of `JavaPlugin`:

```kotlin
class MyPlugin : ColosseumPlugin() {
    override fun onEnable() {
        // Automatic initialization of core components
        // You get instant access to scheduler, logger, etc.
    }
}
```

This provides:
- Automatic component initialization
- Version detection
- Unified API across Spigot/Paper/Folia
- Enhanced logging and scheduling

## Plugin Lifecycle

### Best Practices for Lifecycle

```kotlin
class MyPlugin : ColosseumPlugin() {
    private val tasks = mutableListOf<ScheduledTask>()
    private lateinit var database: Database
    
    override fun onEnable() {
        try {
            // Step 1: I18n
            buildI18nManager {
                setDefaultLanguage("en")
                // ... setup
            }
            
            // Step 2: Commands
            registerCommands {
                addCommand(MyCommand::class.java)
            }
            
            // Step 3: Listeners
            MyListener(this).register()
            
            // Step 4: Tasks or plugin updates
            tasks.add(scheduler.runTaskTimer(0L, 6000L) {
                autoSave()
            })
            
            colosseumLogger.confirm("Plugin enabled successfully!")
            
        } catch (e: Exception) {
            colosseumLogger.error("Failed to enable: ${e.message}")
            server.pluginManager.disablePlugin(this)
        }
    }
    
    override fun onDisable() {
        colosseumLogger.info("Plugin disabled successfully!")
    }
}
```

## Dependency Injection

### Constructor Injection

Colosseum uses constructor-based dependency injection:

```kotlin
// Commands receive plugin instance
class MyCommand(private val plugin: ColosseumPlugin) : ColosseumCommand(plugin) {
    override fun onCommand(/*...*/): Boolean {
        // Access plugin components
        plugin.scheduler.runTask { }
        plugin.colosseumLogger.info("Command executed")
        return true
    }
}

// Listeners receive plugin instance
class MyListener(private val plugin: ColosseumPlugin) : ColosseumListener(plugin) {
    @EventHandler
    fun onEvent(event: PlayerJoinEvent) {
        // Access plugin components
        plugin.i18nManager?.get(event.player, "welcome")
    }
}

// Custom classes receive plugin instance
class MyManager(private val plugin: ColosseumPlugin) {
    fun doSomething() {
        plugin.scheduler.runTaskAsynchronously {
            // Async work
        }
    }
}
```

### Registration Pattern

Commands and listeners are registered via the plugin:

```kotlin
override fun onEnable() {
    // Commands
    registerCommands {
        addCommand(MyCommand::class.java)  // Automatically injects plugin
    }
    
    // Listeners
    MyListener(this).register()  // Manual injection
}
```

## Thread Safety

### Main Thread vs Async Thread

Colosseum automatically handles thread safety:

```kotlin
// ✅ Main thread - Safe for Bukkit API
scheduler.runTask {
    player.teleport(location)
    world.spawnEntity(location, EntityType.ZOMBIE)
}

// ✅ Async thread - Safe for I/O operations
scheduler.runTaskAsynchronously {
    val data = database.query("SELECT * FROM players")
    
    // ❌ DON'T use Bukkit API here!
    // player.sendMessage("Done") // WRONG!
    
    // ✅ Switch back to main thread
    scheduler.runTask {
        player.sendMessage("Done") // CORRECT!
    }
}
```

### Folia Considerations

On Folia, the scheduler uses region-based threading:

```kotlin
// Colosseum handles this automatically
scheduler.runTask {
    // On Folia: Runs in the appropriate region
    // On Spigot/Paper: Runs on main thread
}
```

### Thread-Safe Components

These components are thread-safe:

- `colosseumLogger` - Can log from any thread
- `i18nManager` - Can retrieve messages from any thread
- `serverVersion` - Read-only, thread-safe
- `GSON` - Thread-safe for reading

These are NOT thread-safe (main thread only):

- Player manipulation
- World modification
- Entity creation/modification
- Inventory operations