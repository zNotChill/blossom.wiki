better dialog docs coming soon:tm:

### Example Tab Dialog

```kt
import me.znotchill.blossom.dialog.dialog
import me.znotchill.blossom.dialog.DialogActionsScope
import me.znotchill.blossom.dialog.DialogTabsScope
import me.znotchill.blossom.dialog.DialogType
import net.kyori.adventure.text.Component
import net.kyori.adventure.text.format.TextColor

val d = dialog {
    type = DialogType.TABS
    title = Component.text("Upgrade Station")
    defaultTab = "test_tab"

    page(1) {
        tabs {
            tab {
                key = "test_tab"
                label = Component.text("Test Tab")
                activeLabel = Component.text("Test Tab")
                    .color(TextColor.color(52, 180, 235))
                width = 100
                activeWidth = 120

                click = { p, tab, dialog ->
                    println("i have been clicked by ${p.username}!")
                }

                actions {
                    key = "buy_dirt"
                    label = Component.text("Buy Dirt")
                    tooltip = Component.text("300 credits")
                    click = { p, button, dialog ->
                        // credits is a custom extension, 
                        // used for example purposes
                        if (p.credits >= 300) {
                            p.inventory.addItemStack(ItemStack.of(Material.DIRT))
                        }
                    }
                }
            }
        }
    }
}

d.show(player)
```