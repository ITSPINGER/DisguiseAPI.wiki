This article will explain in short how to update a player's skin properly.

All of this is done within the [``PacketProvider``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/packet/PacketProvider.html) class.

# Setting a skin
When setting a new skin to a player, there are two methods the user of this library should look for:
    <br>
   * [``updateProperties(Player, Skin)``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/packet/PacketProvider.html#updateProperties(org.bukkit.entity.Player,net.pinger.disguise.Skin)) - Which updates the property of the player to the Spigot API
   * [``sendServerPackets(Player)``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/packet/PacketProvider.html#sendServerPackets(org.bukkit.entity.Player)) - Which updates the player for all clients by sending the correct packets

The reason why ``updateProperties(Player, Skin)`` cannot be used alone is that even though the property is updated to the user ``GameProfile`` object,
the same object will not ever get retrieved. That is why we need to ``fake`` destroy the entity and re-add it back to the server by sending a couple of packets.

One may create a method like this to change a skin:
```java
private void setSkin(Player player, Skin skin) {
   // Get the packet provider
   PacketProvider provider = DisguiseAPI.getProvider();

   // Using the provider first update the properties
   // And then send the packets to refresh the player
   provider.updateProperties(player, skin);
   provider.sendServerPackets(player);
}
```

Then all you need to do is call this method

```java
Player somePlayer = ...
Skin someSkin = ...
setSkin(somePlayer, someSkin)
```


