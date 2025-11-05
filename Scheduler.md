# Scheduler

The Colosseum scheduler provides a universal API for task scheduling that works seamlessly across Spigot, Paper, and Folia servers.

## Overview

The scheduler automatically detects your server implementation and uses the appropriate scheduling system:

- **Folia**: Uses region-based scheduling
- **Paper**: Uses modern Paper scheduler API
- **Spigot/Bukkit**: Uses classic Bukkit scheduler

You don't need to worry about which implementation you're using - the API is the same.

### Accessing the Scheduler

```kotlin
class MyPlugin : ColosseumPlugin() {
    override fun onEnable() {
        // Scheduler is available as a property
        scheduler.runTask {
            // Your code here
        }
    }
}
```

## Basic Usage

The scheduler implementation is quite similar to the native Bukkit scheduler.

### Simple Task

```kotlin
// Run a task synchronously (on main thread)
scheduler.runTask {
    // This runs on the main server thread
    player.sendMessage("Hello!")
}
```

### Lambda Syntax

All scheduler methods accept lambda functions:

```kotlin
scheduler.runTask {
    colosseumLogger.info("Task executed!")
}

scheduler.runTaskAsynchronously {
    // Async code here
}
```

## Synchronous Tasks

Synchronous tasks run on the main server thread and can safely interact with the Bukkit API.

### Run Immediately

```kotlin
scheduler.runTask {
    // Modify world, entities, etc.
    player.teleport(location)
    world.spawnEntity(location, EntityType.ZOMBIE)
}
```

### When to Use

Use synchronous tasks when you need to:
- Modify game state (blocks, entities, inventories)
- Interact with the Bukkit API
- Update UI elements
- Trigger events

## Asynchronous Tasks

Asynchronous tasks run on a separate thread and should NOT interact with the Bukkit API directly.

### Run Asynchronously

```kotlin
scheduler.runTaskAsynchronously {
    // Heavy computation
    val result = performExpensiveCalculation()
    
    // If you need to use the result on main thread:
    scheduler.runTask {
        player.sendMessage("Result: $result")
    }
}
```

### When to Use

Use asynchronous tasks for:
- Database operations
- File I/O
- Network requests
- Heavy computations
- Long-running operations

### Important Warning

⚠️ **Never** access Bukkit API from async tasks:

```kotlin
// ❌ WRONG - Will cause crashes
scheduler.runTaskAsynchronously {
    player.sendMessage("This will crash!") // DON'T DO THIS
    world.getBlockAt(location) // DON'T DO THIS
}

// ✅ CORRECT
scheduler.runTaskAsynchronously {
    val data = database.loadData()
    
    scheduler.runTask {
        // Now on main thread, safe to use Bukkit API
        player.sendMessage("Data loaded!")
    }
}
```

## Platform Differences

### Folia Considerations

On Folia, the scheduler uses region-based scheduling. The API handles this automatically, but be aware:

```kotlin
// On Folia, this schedules on the region containing the player
scheduler.runTask {
    // Thread-safe for this region
}

// On Spigot/Paper, this runs on the main thread
// The API is the same!
```

### Paper vs Spigot

Paper provides additional scheduling features. Colosseum uses Paper's improved scheduler when available:

```kotlin
// Works on both Paper and Spigot
scheduler.runTaskAsynchronously {
    // Auto-detects and uses best available scheduler
}
```