Before you are able to use this library, you need to download it and install it on your local machine.

## Dependency 

To install this repository, you should follow the next steps:

1. Clone this repository: ``git clone https://github.com/ITSPINGER/DisguiseAPI.git``
2. Enter into the directory folder: ``cd DisguiseAPI``
3. Build the project using Maven: ``mvn clean install``

After the project has finished building, you may now use the project in your projects.

#### Maven
```xml
<dependency>
  <groupId>net.pinger.disguise</groupId>
  <artifactId>API</artifactId>
  <version>1.0-SNAPSHOT</version> <!-- At time of writing, 1.0-SNAPSHOT is the latest version. See the pom.xml for the latest version -->
  <scope>provided</scope> <!-- No need for compiling it since it is already included within the plugin -->
</dependency>
```

#### Gradle
```gradle
dependencies {
    // No need for compiling it since it is already included within the plugin
    compileOnly 'net.pinger.disguise:API:1.0-SNAPSHOT'
}
```

## Configuration

Since it is required to already have the DisguiseAPI in your plugins in order to maintain functionality, you should also add this plugin to depend section in your ``plugin.yml`` file:

```yml
main: net.pinger.skinsetter.SkinSetter
version: 1.0
name: SkinSetter
depend: [DisguiseAPI]
api-version: 1.13
```

Every plugin also should check the return value of ``DisguiseAPI#getProvider()``.
<br>
This class is essential because depending on the server version, a different [``PacketProvider``](https://github.com/itspinger/DisguiseAPI/blob/master/API/src/main/java/net/pinger/disguise/packet/PacketProvider.java) will be set. 

You can find out more about the ``PacketProvider`` class [here](https://itspinger.github.io/DisguiseAPI/net/pinger/disguise/packet/PacketProvider.html).
<br>
Example of how one should configure the plugin in the ``onEnable`` method.
```java
    @Override
    public void onEnable() {
        // This might happen with new versions
        // Or with versions older than 1.8
        // And the plugin will not have it's core functionality
        // So it is advised to disable it
        if (DisguiseAPI.getProvider() == null) {
            getLogger().info("Failed to find the provider for this version");
            getLogger().info("Disabling...");

            // Disable the plugin
            this.getPluginLoader().disablePlugin(this);
            return;
        }
    }
```


