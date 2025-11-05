The Colosseum command system provides a powerful and type-safe way to create commands with automatic argument parsing, tab completion, and validation.

## Basic Command Creation

To create a command, extend the `ColosseumCommand` class:

```kotlin
import me.spartacus04.colosseum.ColosseumPlugin
import me.spartacus04.colosseum.commandHandling.command.ColosseumCommand
import org.bukkit.entity.Player

class MyCommand(plugin: ColosseumPlugin) : ColosseumCommand(plugin) {
    override val commandData = commandDescriptor("mycommand") {
        description = "My custom command"
        aliases = setOf("mc", "mycmd")
    }

    override fun executePlayer(ctx: CommandContext<Player>) {
        ctx.sender.sendMessage("Command executed by player!")
    }
}
```

### Command Descriptor

The `commandDescriptor` helper function simplifies command configuration:

```kotlin
override val commandData = commandDescriptor("commandname") {
    // Set description
    description = "This is what the command does"
    
    // Set aliases
    aliases = setOf("alias1", "alias2")
    
    // Set permissions
    permissions = setOf("myplugin.command.use")
    
    // Add required arguments
    arguments.add(ArgumentString("name"))
    arguments.add(ArgumentInteger("amount"))
    
    // Add optional arguments
    optionalArguments.add(ArgumentBoolean("force"))
}
```

### Command Execution Methods

Override the appropriate execution method based on who can use the command:

```kotlin
// For player-only commands
override fun executePlayer(ctx: CommandContext<Player>) {
    val player = ctx.sender
    player.sendMessage("Hello ${player.name}!")
}

// For console-only commands
override fun executeConsole(ctx: CommandContext<ConsoleCommandSender>) {
    ctx.sender.sendMessage("Executed from console")
}

// For command block commands
override fun executeCommandBlock(ctx: CommandContext<BlockCommandSender>) {
    ctx.sender.sendMessage("Executed from command block")
}

// For commands that work with any sender type
override fun execute(ctx: CommandContext<CommandSender>): Unit? {
    ctx.sender.sendMessage("Works for anyone!")
    return Unit // Return Unit to prevent calling sender-specific methods
}
```

**Note**: If you override `execute()` and return a non-null value, the sender-specific methods won't be called. Return `null` to fall through to sender-specific handlers.

## Command Arguments

Colosseum provides built-in argument types with automatic parsing and validation:

### Available Argument Types

| Argument Type | Description | Example |
|--------------|-------------|---------|
| `ArgumentString` | String argument | "hello" |
| `ArgumentInteger` | Integer number | 42 |
| `ArgumentDecimal` | Decimal number | 3.14 |
| `ArgumentBoolean` | Boolean value | true/false |
| `ArgumentPlayers` | One or more players | @a, @p, PlayerName |
| `ArgumentEntities` | One or more entities | @e |
| `ArgumentLocation` | World location | ~ ~1 ~ or 100 64 200 |
| `ArgumentMaterial` | Material type | STONE, DIAMOND |
| `ArgumentTeam` | Scoreboard team | RedTeam |
| `ArgumentTime` | Time in ticks | 1d, 20t, 1s |

### Adding Arguments

```kotlin
override val commandData = commandDescriptor("give") {
    // Required arguments
    arguments.add(ArgumentPlayers(singlePlayer = true))
    arguments.add(ArgumentMaterial())
    arguments.add(ArgumentInteger(suggestedValues = listOf(3, 4, 5)))
    
    // Optional arguments
    optionalArguments.add(ArgumentString(suggestedValues = "suggestedText"))
}
```

### Accessing Parsed Arguments

Arguments are automatically parsed and validated. Access them through the `CommandContext`:

```kotlin
override val commandData = commandDescriptor("give") {
    arguments.add(ArgumentPlayers(singlePlayer = true))
    arguments.add(ArgumentMaterial())
    arguments.add(ArgumentInteger(suggestedValues = listOf(3, 4, 5)))
}

override fun executePlayer(ctx: CommandContext<Player>) {
    // Access parsed arguments from the context
    val targets = ctx.getArgument<List<Player>>(0)
    val material = ctx.getArgument<Material>(1)
    val amount = ctx.getArgument<Int>(2)
    
    targets.forEach { target ->
        target.inventory.addItem(ItemStack(material, amount))
    }
    
    ctx.sender.sendMessage("Gave $amount $material to ${targets.size} players")
}
```

### Greedy String Arguments

For arguments that consume the rest of the input:

```kotlin
arguments.add(ArgumentString("message", greedy = true))
```

**Note**: Greedy arguments must be the last argument in your command.

## Nested Commands

Create sub-commands using `ColosseumNestedCommand`:

```kotlin
import me.spartacus04.colosseum.commandHandling.command.ColosseumNestedCommand

class AdminCommand(plugin: ColosseumPlugin) : ColosseumNestedCommand(plugin, "admin", listOf(
        ReloadSubCommand::class.java,
        ConfigSubCommand::class.java
    )) {

    override val commandData = commandDescriptor("admin") {
        description = "Admin command with subcommands"
        permissions = setOf("myplugin.admin")
        subCommandName = "action" // Name shown in tab completion
    }
}

// Sub-command example
class ReloadSubCommand(plugin: ColosseumPlugin) : ColosseumCommand(plugin) {
    override val commandData = commandDescriptor("reload") {
        description = "Reload the plugin"
    }

    override fun execute(ctx: CommandContext<CommandSender>): Unit {
        ctx.sender.sendMessage("Plugin reloaded!")
        // Reload logic here
    }
}
```

## Command Registration

### Registering Commands

In your plugin's `onEnable()`:

```kotlin
override fun onEnable() {
    registerCommands {
        // Register individual commands
        addCommand(MyCommand::class.java)
        addCommand(AdminCommand::class.java)
        
        // Or register multiple at once
        addCommands(
            MyCommand::class.java,
            AdminCommand::class.java,
            AnotherCommand::class.java
        )
    }
}
```

### Main Command Registration

Create a base command that lists all sub-commands:

```kotlin
override fun onEnable() {
    registerCommands {
        addCommands(
            HelpCommand::class.java,
            ReloadCommand::class.java,
            ConfigCommand::class.java
        )
        
        // Register main command - shows list of all commands
        registerMainCommand("myplugin")
    }
}
```

When players type `/myplugin`, they'll see a list of available sub-commands.

### Plugin.yml Configuration

Don't forget to declare your commands in `plugin.yml`:

```yaml
commands:
  mycommand:
    description: My custom command
    usage: /mycommand
    aliases: [mc, mycmd]
    permission: myplugin.command.use
    permission-message: You don't have permission!
  
  admin:
    description: Admin command
    usage: /admin <action>
    permission: myplugin.admin
  
  myplugin:
    description: Main plugin command
    usage: /myplugin
```

## Permissions

### Setting Permissions

```kotlin
override val commandData = commandDescriptor("admin") {
    permissions = setOf("myplugin.admin", "myplugin.moderator")
}
```

### Multiple Permissions

The command requires **any** of the specified permissions (AND logic):

```kotlin
permissions = setOf("myplugin.admin", "myplugin.moderator")
// User needs either myplugin.admin AND myplugin.moderator
```

### Sender Type Restrictions

Restrict commands to specific sender types by only overriding the relevant execution method:

```kotlin
// Only players can use this command
override fun executePlayer(ctx: CommandContext<Player>) {
    ctx.sender.sendMessage("This works for players only!")
}

// If console tries to use it, they'll get an error message automatically
```

For commands that work for multiple sender types, override multiple methods:

```kotlin
override fun executePlayer(ctx: CommandContext<Player>) {
    ctx.sender.sendMessage("Player-specific logic")
}

override fun executeConsole(ctx: CommandContext<ConsoleCommandSender>) {
    ctx.sender.sendMessage("Console-specific logic")
}
```

## Version Compatibility

Make commands version-specific using annotations:

### Minimum Version

```kotlin
@VersionCompatibilityMin("1.16")
class NewCommand(plugin: ColosseumPlugin) : ColosseumCommand(plugin) {
    // This command only works on 1.16+
}
```

### Version Range

```kotlin
@VersionCompatibilityRange("1.13", "1.19")
class SpecificVersionCommand(plugin: ColosseumPlugin) : ColosseumCommand(plugin) {
    // This command only works between 1.13 and 1.19
}
```

### Revision Compatibility

For Paper-specific revisions:

```kotlin
@RevisionCompatibilityMin(MinecraftRevisions.v1_19_R1)
class PaperCommand(plugin: ColosseumPlugin) : ColosseumCommand(plugin) {
    // This command requires specific Paper revision
}
```

The command system will automatically skip incompatible commands during registration.

## Error Handling

The framework provides automatic error handling with i18n support:
- Missing arguments
- Invalid argument types
- Permission denied
- Wrong sender type

## Tab Completion

Tab completion is handled automatically based on your argument types. No need to override `onTabComplete` in most cases!

### Automatic Tab Completion

Arguments automatically provide context-aware tab completion:
- `ArgumentPlayers` - Online player names and selectors (@a, @p, @e, etc.)
- `ArgumentMaterial` - All materials (STONE, DIAMOND, etc.)
- `ArgumentBoolean` - true/false
- `ArgumentTeam` - Registered scoreboard teams
- `ArgumentLocation` - Coordinate suggestions (~ ~ ~)
- `ArgumentEntities` - Entity selectors

### Custom Tab Completion

If you need custom tab completion beyond what arguments provide, you can override `onTabComplete`:

```kotlin
override fun onTabComplete(
    sender: CommandSender,
    command: Command,
    alias: String,
    args: Array<out String>
): List<String>? {
    // Your custom logic here
    return listOf("custom", "options")
}
```

## Creating Custom Arguments

You can create custom argument types to parse and validate specific data types for your commands.

### Understanding the Argument System

Colosseum provides three base classes for creating arguments:

1. **`Argument<T>`** - For arguments that consume exactly **1 input string**
2. **`ArgumentComp<T>`** - For arguments that consume **multiple input strings**
3. **`ParsableArgument<T>`** - The base class for all arguments (rarely extended directly)

### CommandContext API

The `CommandContext<T>` class provides access to command execution data:

```kotlin
class CommandContext<T : CommandSender>(
    val sender: T,           // The command sender (Player, Console, etc.)
    val args: Array<out Any> // Parsed arguments
) {
    // Type-safe argument access
    inline fun <reified H> getArgument(index: Int): H
    
    // Get number of arguments
    fun size(): Int
}
```

**Example usage:**

```kotlin
override fun executePlayer(ctx: CommandContext<Player>) {
    // Access by index with manual casting
    val amount = ctx.args[0] as Int
    
    // Or use type-safe getter
    val amount = ctx.getArgument<Int>(0)
    
    // Check argument count
    if (ctx.size() > 1) {
        val optionalArg = ctx.args[1]
    }
}
```

### Creating Single-Value Arguments

Extend `Argument<T>` for arguments that parse a single string:

```kotlin
import me.spartacus04.colosseum.commandHandling.argument.Argument
import me.spartacus04.colosseum.commandHandling.exceptions.MalformedArgumentException
import org.bukkit.ChatColor
import org.bukkit.command.CommandSender

class ArgumentGameMode : Argument<GameMode>() {
    override fun parse(input: String, sender: CommandSender): GameMode {
        return when (input.lowercase()) {
            "survival", "s", "0" -> GameMode.SURVIVAL
            "creative", "c", "1" -> GameMode.CREATIVE
            "adventure", "a", "2" -> GameMode.ADVENTURE
            "spectator", "sp", "3" -> GameMode.SPECTATOR
            else -> throw MalformedArgumentException(input, "gamemode")
        }
    }

    override fun suggest(input: String, sender: CommandSender): List<String> {
        val modes = listOf("survival", "creative", "adventure", "spectator")
        return modes.filter { it.startsWith(input.lowercase()) }
    }

    override fun getParamFormat(isOptional: Boolean): String =
        if (isOptional)
            "${ChatColor.RESET}[${ChatColor.DARK_PURPLE}gamemode${ChatColor.RESET}]"
        else
            "${ChatColor.RESET}<${ChatColor.LIGHT_PURPLE}gamemode${ChatColor.RESET}>"
}
```

**Usage:**

```kotlin
override val commandData = commandDescriptor("gamemode") {
    arguments.add(ArgumentGameMode())
}

override fun executePlayer(ctx: CommandContext<Player>) {
    val gameMode = ctx.getArgument<GameMode>(0)
    ctx.sender.gameMode = gameMode
}
```

### Creating Multi-Value Arguments

Extend `ArgumentComp<T>` for arguments that consume multiple strings:

```kotlin
import me.spartacus04.colosseum.commandHandling.argument.ArgumentComp
import org.bukkit.ChatColor
import org.bukkit.command.CommandSender

/**
 * Parses a time range like "10:00 18:00" into a pair of integers.
 */
class ArgumentTimeRange : ArgumentComp<Pair<Int, Int>>(2) {
    override fun parseComplete(input: List<String>, sender: CommandSender): Pair<Int, Int> {
        val start = input[0].toIntOrNull() 
            ?: throw MalformedArgumentException(input[0], "time (0-24000)")
        val end = input[1].toIntOrNull() 
            ?: throw MalformedArgumentException(input[1], "time (0-24000)")
        
        if (start !in 0..24000 || end !in 0..24000) {
            throw MalformedArgumentException(input.joinToString(" "), "time range")
        }
        
        return Pair(start, end)
    }

    override fun suggest(input: List<String>, sender: CommandSender): List<String> {
        return listOf("0", "6000", "12000", "18000")
            .filter { it.startsWith(input.lastOrNull() ?: "") }
    }

    override fun getParamFormat(isOptional: Boolean): String =
        if (isOptional)
            "${ChatColor.RESET}[${ChatColor.DARK_PURPLE}start end${ChatColor.RESET}]"
        else
            "${ChatColor.RESET}<${ChatColor.LIGHT_PURPLE}start end${ChatColor.RESET}>"
}
```

**Usage:**

```kotlin
override val commandData = commandDescriptor("schedule") {
    arguments.add(ArgumentTimeRange())
}

override fun executePlayer(ctx: CommandContext<Player>) {
    val (start, end) = ctx.getArgument<Pair<Int, Int>>(0)
    ctx.sender.sendMessage("Scheduled from $start to $end")
}
```

### Greedy Arguments

For arguments that consume all remaining input, set `consumes = -1`:

```kotlin
class ArgumentGreedyString : ArgumentComp<String>(-1) {
    override fun parseComplete(input: List<String>, sender: CommandSender): String {
        return input.joinToString(" ")
    }

    override fun suggest(input: List<String>, sender: CommandSender): List<String> {
        return emptyList() // No suggestions for greedy strings
    }

    override fun getParamFormat(isOptional: Boolean): String =
        "${ChatColor.RESET}<${ChatColor.LIGHT_PURPLE}message...${ChatColor.RESET}>"
}
```

**Note:** Greedy arguments must be the last argument in your command.

### Exception Handling

You must throw an appropriate exception for an error message to pop up. Right now the only exceptions supported are:

- `MalformedArgumentException(input, expectedType)` - Invalid argument format
- `InvalidSenderException(sender, at)` - Wrong sender type for argument
- `IllegalCommandStateException(key)` - Invalid command state (e.g., no players online)
- `InsufficientConsumesArgumentCompException(got, expected, at)` - Not enough inputs
- `MalformedCommandException(got, expected)` - Unexpected amount of arguments