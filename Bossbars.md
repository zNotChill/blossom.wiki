Blossom makes it very easy to create and track bossbars. The tracking is done automatically internally by the library.

### Bossbar Example
```kt
import net.kyori.adventure.bossbar.BossBar
import me.znotchill.blossom.bossBar
import me.znotchill.blossom.bossbar.show
import me.znotchill.blossom.extensions.bossBar
import me.znotchill.blossom.extensions.hasBossBar
import net.kyori.adventure.text.Component

if (!player.hasBossBar("ready_up")) {
    val bar = bossBar("ready_up") {
        text = Component.text("Ready Up!")
        progress = 0.5f
        color = BossBar.Color.BLUE
        overlay = BossBar.Overlay.NOTCHED_20
    }

    bar.show(player)
}
```

Updating the existing bossbar is just as simple:
```kt
val readyUpBar = player.bossBar("ready_up")
readyUpBar?.update {
    progress = 1f
    color = BossBar.Color.PINK
    // ...other properties
}
```

Aswell as hiding a bossbar:
```kt
val readyUpBar = player.bossBar("ready_up")
readyUpBar?.hide()
```
