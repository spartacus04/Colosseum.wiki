Colosseum provides a powerful configuration system using the `FileBind` class that automatically handles JSON configuration files with comments.

## Basic Configuration

### Configuration Class

Create a configuration class that extends `FileBind`:

```kotlin
import me.spartacus04.colosseum.config.ConfigField
import me.spartacus04.colosseum.config.FileBind
import me.spartacus04.colosseum.ColosseumPlugin


class MyPlugin : ColosseumPlugin() {
    val config = FileBind.create(PluginConfig::class.java)

    override fun onEnable() {
        // reads from file
        config.read()

        // saves to file
        config.save()

        // reads from json
        config.parseFromJson("json text")

        // access fields directly
        config.serverName = "Edited server name"
    }
}


class PluginConfig : FileBind("config.json", PluginConfig::class.java, MyPlugin.INSTANCE) {
    
    @ConfigField(
        name = "server-name",
        description = "The name of the server",
        defaultValue = "My Server"
    )
    var serverName: String = "My Server"
    
    @ConfigField(
        name = "max-players",
        description = "Maximum number of players allowed",
        defaultValue = "100"
    )
    var maxPlayers: Int = 100
    
    @ConfigField(
        name = "enable-feature",
        description = "Whether to enable the special feature",
        defaultValue = "true"
    )
    var enableFeature: Boolean = true
}

```

**note**: You can also use data classes

## ConfigField Annotation

The `@ConfigField` annotation marks fields for configuration and adds metadata for JSON comments.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `name` | String | The key name (used for documentation) |
| `description` | String | Description added as comment in JSON |
| `defaultValue` | String | Default value shown in comment |

## SerializedName Support

You can use GSON's `@SerializedName` annotation to customize JSON property names:

```kotlin
import com.google.gson.annotations.SerializedName

class AdvancedConfig : FileBind("config.json", AdvancedConfig::class.java, PLUGIN) {
    
    @ConfigField(
        name = "database-host",
        description = "Database server address",
        defaultValue = "localhost"
    )
    @SerializedName("db_host")
    var databaseHost: String = "localhost"
    
    @ConfigField(
        name = "database-port",
        description = "Database server port",
        defaultValue = "3306"
    )
    @SerializedName("db_port")
    var databasePort: Int = 3306
    
    companion object {
        lateinit var PLUGIN: ColosseumPlugin
    }
}
```

Generates:
```jsonp
{
    // Database server address (Default value: localhost)
    "db_host": "localhost",
    
    // Database server port (Default value: 3306)
    "db_port": 3306
}
```

**Note**: When `@SerializedName` is present, it takes precedence over the property name for the JSON key.

