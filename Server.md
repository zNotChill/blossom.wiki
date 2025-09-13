Blossom implements a custom BlossomServer class to reduce Minestom boilerplate.

`BlossomServer#start` allows you to start the server and define:
- the address
- the port 
- and whether it uses Mojang authentication or not.

### Server Example
```kt
object Server : BlossomServer() {
    override fun preLoad() {
        registerEvents()
    }

    override fun postLoad() {
        brand = "Blossom"
    }
}

Server.start(
    address = "0.0.0.0",
    port = 25565,
    auth = true
)
```