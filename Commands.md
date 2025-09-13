In Blossom, the list of possible arguments are:
- `entityArgument`
- `blockStateArgument`
- `particleArgument`
- `timeArgument`
- `componentArgument`
- `nbtArgument`
- `enumArgument`

Other primitives + UUID are available under the `argument` function.

As of now, this list of `argument` supported types is exhaustive.
```kt
val arg = argument<String>("arg")
val arg = argument<Int>("arg")
val arg = argument<Long>("arg")
val arg = argument<Double>("arg")
val arg = argument<Float>("arg")
val arg = argument<Boolean>("arg")
val arg = argument<UUID>("arg")
```

Each argument function returns a Minestom `ArgumentBuilder` so existing snytax is the same, such as tab completion and default values.

### Gamemode Command (Enum Example)

In default and syntax blocks, the CommandSender is automatically available so you don't need to do `sender.sendMessage` for example.

```kt
command("gamemode") {
    default<ConsoleSender> {
        sendMessage("You must be a player to use this command.")
        return@default
    }

    default<Player> {
        sendMessage("usage: /gamemode <ADVENTURE/CREATIVE/SPECTATOR/SURVIVAL>")
        return@default
    }

    val value1 = enumArgument<GameMode>("gamemode")

    syntax(value1) { value1 ->
        sendMessage("Your gamemode was changed to $value1.")
        gameMode = value1
    }
}
```
