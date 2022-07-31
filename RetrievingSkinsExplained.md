DisguiseAPI provides multiple ways to retrieve [``Skin``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/Skin.html) objects. All of this is done within the [``SkinManager``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/SkinManager.html) class.
<br>
More information about skins can be found [here](https://github.com/itspinger/DisguiseAPI/wiki/SkinsExplained)

Skin retrieval is needed for changing the skin of the player. Without this class, we wouldn't be able to 
change the skin of the player, because there would be no reason for the ``Skin`` class to exist.

### Getting a Skin from an Image

Retrieving a skin from an image can be done by using the [``#getFromImage(String, Consumer<Response<Skin>> response)``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/SkinManager.html#getFromImage(java.lang.String,java.util.function.Consumer)) method. If you are unfamiliar with the [``Response<T>``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/response/Response.html) class, you can read about it here. 
<br>
This method is an asynchronous method that uses the provided image url to make a request to the [``Mineskin``](https://mineskin.org/) service.

Because this method runs asynchronously, we're using a ``Consumer<Response<Skin>>`` to determine the success of the response. The success of the method is determined by the return value of [``Response#success()``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/response/Response.html#success()) function. If a response to this method is successful, the url will be cached in order to minimize the calls to the  REST API. 

#### Example of how you can fetch a skin
```java
String skinUrl = "https://imgur.com//someLink";

// Using the SkinManager
// Try to get the skin from the url
DisguiseAPI.getSkinManager().getFromImage(skinUrl, response -> {
        // Check if the response failed
        if (!response.success()) {
            // Do something here
            // If the request was unsuccessful
            return;
        }

        this.skin = response.get();
});
```

### Other ways of retrieving skins

Other than getting skin from an image, there are other ways you can do that inside of the ``SkinManager`` class.

| **Method**                | **Description**                              |
|---------------------------|----------------------------------------------|
| [``getFromMojang(String)``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/SkinManager.html#getFromMojang(java.lang.String)) | Returns a skin based on the playerName       |
| [``getFromMojang(UUID)``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/SkinManager.html#getFromMojang(java.util.UUID))   | Returns a skin based on the id of the player |

Both of these methods run synchronously, and they throw [``UserNotFoundException``](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/exception/UserNotFoundException.html) if the specified user
was not found. They ``may`` return null depending on if another error has been thrown, like ``IOException``.

#### Example of how you can fetch these types of skins
```java
Skin skinFromName = DisguiseAPI.getSkinManager().getFromMojang("Tylarzz");
Skin skinFromUuid = DisguiseAPI.getSkinManager().getFromMojang(someUuid);
```