# MinecraftServer
``MinecraftServer`` is a ``utility`` class often used for providing backward compatibility for plugins. But not only can
it be used for comparing Minecraft versions, it can also be used when comparing plugin versions.

MinecraftServer class consists of one ``MinecraftServer(String)`` constructor which creates a new object
based on the ``version (string)``.

### Static methods
| **Method**          | **Description**                                                               |
|---------------------|-------------------------------------------------------------------------------|
| ``fromRaw(String)`` | Creates a new MinecraftServer object by using the Bukkit.getVersion() pattern |
| ``fromRaw()``       | Creates a new MinecraftServer object with Bukkit.getVersion() version         |

### Member methods
| **Method**            | **Description**                                                                       |
|-----------------------|---------------------------------------------------------------------------------------|
| ``getVersion()``      | Returns the version of this MinecraftServer object                                    |
| ``isVersion(String)`` | Checks if the version is equal to another version                                     |
| ``atLeast(String)``   | Checks if the version is at least another version (for comparing two server versions) |