Skin is a texture that is being placed on the player. Each player has one. It can either be the default one
which is provided by Mojang or a custom one created and set by the user itself.

In the game, a skin is represented by ``two Base64`` values: ``value`` and ``signature``. 
In the DisguiseAPI, the [``Skin``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/Skin.html) class is a wrapper for these 2 values. One can obtain or modify these two properties by using the ``GameProfile`` class of the ``Player``. 

With this wrapper you can do multiple things:
* Convert it to a ``JsonObject`` and save it in a ``JSON`` file
* Obtain the ``Skull`` of a player 
* Create a new Property object based on the value and signature

### General
| **Method**       | **Description**                                             |
|------------------|-------------------------------------------------------------|
| [``getValue()`` ](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/Skin.html#getValue())  | Returns the `Base64` value of the skin                      |
| [``getSignature()``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/Skin.html#getSignature()) | Returns the `Base64` signature of the skin                  |
| [``toSkull()``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/Skin.html#toSkull())   | Returns an ``ItemStack`` representing the skull of the skin |
| [``toJsonObject()``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/Skin.html#toJsonObject()) | Returns a ``json`` representation of the object                 |