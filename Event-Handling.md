# Event Handling

Colosseum provides a simplified event handling system with automatic registration and version compatibility checking.

## Basic Event Listener

Create event listeners by extending `ColosseumListener`:

```kotlin
import me.spartacus04.colosseum.ColosseumPlugin
import me.spartacus04.colosseum.listeners.ColosseumListener
import org.bukkit.event.EventHandler
import org.bukkit.event.player.PlayerJoinEvent
import org.bukkit.event.player.PlayerQuitEvent

class PlayerListener(plugin: ColosseumPlugin) : ColosseumListener(plugin) {
    
    @EventHandler
    fun onPlayerJoin(event: PlayerJoinEvent) {
        val player = event.player
        event.joinMessage = "Welcome, ${player.name}!"
        
        // Use i18n for messages
        player.sendI18n("welcome", "player" to player.name)
    }
    
    @EventHandler
    fun onPlayerQuit(event: PlayerQuitEvent) {
        event.quitMessage = "Goodbye, ${event.player.name}!"
    }
}
```

## Listener Registration

### Manual Registration

Register listeners in your plugin's `onEnable()`:

```kotlin
class MyPlugin : ColosseumPlugin() {
    override fun onEnable() {
        // Register a single listener
        PlayerListener(this).register()
        
        // Register multiple listeners
        BlockListener(this).register()
        EntityListener(this).register()
    }
}
```

### Storing Listener References

If you need to unregister listeners later:

```kotlin
class MyPlugin : ColosseumPlugin() {
    private lateinit var playerListener: PlayerListener
    
    override fun onEnable() {
        playerListener = PlayerListener(this)
        playerListener.register()
    }
    
    override fun onDisable() {
        playerListener.unregister()
    }
}
```

### Automatic Version Checking

The `register()` method automatically checks version compatibility:

```kotlin
@VersionCompatibilityMin("1.16")
class ModernListener(plugin: ColosseumPlugin) : ColosseumListener(plugin) {
    // This listener only registers on 1.16+
    
    @EventHandler
    fun onSomeModernEvent(event: SomeEvent) {
        // Handle event
    }
}

// In plugin
ModernListener(this).register() // Automatically skipped on older versions
```

## Packet Listeners

For advanced packet handling, use `ColosseumPacketListener`:

```kotlin
import me.spartacus04.colosseum.ColosseumPlugin
import me.spartacus04.colosseum.listeners.ColosseumPacketListener
import com.github.retrooper.packetevents.event.PacketListener
import com.github.retrooper.packetevents.event.PacketReceiveEvent
import com.github.retrooper.packetevents.protocol.packettype.PacketType

class MyPacketListener(plugin: ColosseumPlugin) : ColosseumPacketListener(plugin), PacketListener {
    
    override fun onPacketReceive(event: PacketReceiveEvent) {
        if (event.packetType == PacketType.Play.Client.PLAYER_POSITION) {
            // Handle player movement packet
        }
    }
}
```

### Registering Packet Listeners

```kotlin
override fun onEnable() {
    MyPacketListener(this).register()
}
```

**Note**: Packet listeners require the PacketEvents library as a dependency.

## Version Compatibility

### Minimum Version

Only register the listener on specific versions or higher:

```kotlin
@VersionCompatibilityMin("1.17")
class CopperListener(plugin: ColosseumPlugin) : ColosseumListener(plugin) {
    
    @EventHandler
    fun onCopperOxidize(event: SomeEvent) {
        // This only runs on 1.17+ where copper exists
    }
}
```

### Version Range

Register only within a specific version range:

```kotlin
@VersionCompatibilityRange("1.13", "1.16")
class LegacyWaterListener(plugin: ColosseumPlugin) : ColosseumListener(plugin) {
    
    @EventHandler
    fun onWaterEvent(event: SomeEvent) {
        // Only registers between 1.13 and 1.16
    }
}
```