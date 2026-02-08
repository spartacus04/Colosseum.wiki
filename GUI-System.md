The Colosseum GUI library provides a powerful and type safe way to create inventory guis, with automatic support for virtual inventories and most basic functionalities.

## GUI Creation
To create a GUI, use the `Gui.buildAndOpen` method:

```kotlin
import me.spartacus04.colosseum.gui.Gui
import me.spartacus04.colosseum.ColosseumPlugin
import org.bukkit.entity.Player

fun createMyGui(plugin: ColosseumPlugin, player: Player) {
    Gui.buildAndOpen(plugin) {
        // Player must be set always
        setPlayer(player)
        // Whether the player can close the GUI
        allowClose(true)
        
        setTitle("My GUI Title")

        setStructure(
            "xxxxxxxxx",
            "xxxxpxxxx",
            "xxxxxxxxx"
        )

        setBinding(
            'x',
            SimpleItemProvider(ItemStack(Material.BLACK_STAINED_GLASS_PANE))
        )
    }
}
```

Empty chars can be used as padding for readability, and will not be used by the structure. Chars that aren't bound to anything will be considered an empty slot.

## Custom Item Providers

Item providers define what is shown in a slot and how it behaves when clicked. Every slot in a GUI is backed by an `ItemProvider`. You can make your own by extending `AbstractItemProvider`

### Built-in item providers

|Provider | Description| 
|-- | --|
|SimpleItemProvider | Static item that does nothing when clicked.|
|CommandItemProvider | Executes a command when clicked.|
|CycleItemProvider | Cycles through items each time it is clicked.|
|AutoCycleItemProvider | Automatically cycles items on a timer.|
|AsyncItemProvider | Shows a placeholder until the real provider loads asynchronously.|
|ScrollItemProvider | Scrolls a virtual inventory when clicked.|

### Custom ItemProvider example

```kotlin
class MyItemProvider(private val item: ItemStack) : AbstractItemProvider() {
    override fun getItem() = item

    override fun onClick(clickEvent: InventoryClickEvent) {
        clickEvent.whoClicked.sendMessage("Clicked!")
    }
}
```

## Virtual Inventories
A `VirtualInventory` acts as a data container for ItemStacks. It handles the synchronization between what the player sees in the GUI and the actual data stored in your plugin. That means a single inventory can back up multiple guis.

### Usage in GUI

You can bind slots in your GUI structure directly to a virtual inventory.

```kotlin
import me.spartacus04.colosseum.gui.Gui
import me.spartacus04.colosseum.ColosseumPlugin
import me.spartacus04.colosseum.gui.virtualInventory.VirtualInventory
import org.bukkit.entity.Player

val myInventory = VirtualInventory(27)

fun createMyGui(plugin: ColosseumPlugin, player: Player) {
    Gui.buildAndOpen(plugin) {
        // Player must be set always
        setPlayer(player)
        // Whether the player can close the GUI
        allowClose(true)
        
        setTitle("My GUI Title")

        setStructure(
            "xxxxxxxxx",
            "xxxxxxxxx",
            "xxxxxxxxx"
        )

        setBinding(
            'x',
            myVirtualInventory,
            Gui.Builder.DirectionMarker.VERTICAL
        )
    }
}
```

The marker parameter dictates in which order in the GUI the virtual inventory should render items. You can also assign an identifier (optional, auto assigned incrementally if not specified).

### Handling Interactions

The system uses a specialized event to manage how items move between the player and the virtual container.

#### VirtualInventoryInteractEvent

When a player clicks or drags items, a `VirtualInventoryInteractEvent` is fired. This event calculates the exact "delta" of the transaction, making it easy to see what changed without parsing raw Bukkit slots.
- SlotChange: Represents a specific change, including `oldItem`, `newItem`, and helper properties like `isAdd`, `isRemove`, `isUpdate`, or `isSwap`.
- Cursor Tracking: Access `oldCursor` and `newCursor` to see what the player is holding.
- Validation: You can call isCancelled = true at any time to revert the interaction.

For a full list of properties and methods, please refer to the [Javadocs](https://spartacus04.github.io/Colosseum/-colosseum/me.spartacus04.colosseum.gui.virtualInventory/-virtual-inventory-interact-event/index.html).

#### Custom implementations

To catch this event you can create your own implementation of the VirtualInventory.

```kotlin
class MyDataInventory(size: Int) : VirtualInventory(size) {
    override fun onPreUpdateEvent(event: VirtualInventoryInteractEvent) {
        // Logic before the inventory is updated (e.g., custom validation)
    }

    override fun onPostUpdateEvent(event: VirtualInventoryInteractEvent) {
        // Logic after the update (e.g., saving to a database)
        val player = event.player
        player.sendMessage("Inventory updated!")
    }
}
```

#### Inventory scrolling
The `ScrollItemProvider` allows you to create dynamic navigation for your Virtual Inventories. Instead of traditional single page, this system uses a sliding window that moves across the virtual inventory's slots.

A scroll provider shifts the "view" of a Virtual Inventory by a specified amount. For example, if your GUI displays 9 slots of a 54-slot virtual inventory, scrolling by 9 moves the view to the next row.

To create a scroll button, extend `ScrollItemProvider` and define the visual look of the button in `getItem()`.

```kotlin
class MyScrollButton(
    amount: Int, 
    inventoryId: Int, 
    private val material: Material,
    private val name: String
) : ScrollItemProvider(amount, inventoryId) {

    override fun getItem(): ItemStack {
        // Use this.gui.canScroll to check if the button should look "active"
        val active = this.gui.canScroll(inventoryId, scrollAmount)
        
        return ItemStack(if (active) material else Material.BARRIER).apply {
            itemMeta = itemMeta?.apply { setDisplayName(if (active) name else "End of list") }
        }
    }
}
```

You can then add this Provider to the GUI using the previous methods