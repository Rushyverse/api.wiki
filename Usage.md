# Create a server

To create a server, you need to create a class that extends `RushyServer` and override the `start` method
and configuration classes to load the configuration of the server.

***Configuration classes***

The interfaces for configuration are located in
this [file](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/configuration/IConfiguration.kt).

```kotlin
import com.github.rushyverse.api.configuration.BungeeCordConfiguration
import com.github.rushyverse.api.configuration.IConfiguration
import com.github.rushyverse.api.configuration.IServerConfiguration
import com.github.rushyverse.api.configuration.VelocityConfiguration
import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable

@Serializable
data class MyConfiguration(
    @SerialName("server")
    override val server: MyServerConfiguration
) : IConfiguration

@Serializable
data class MyServerConfiguration(
    override val port: Int,
    override val world: String,
    override val onlineMode: Boolean,
    override val bungeeCord: BungeeCordConfiguration,
    override val velocity: VelocityConfiguration
) : IServerConfiguration
```

If when you start your application, you have an error like this:

**Your current kotlinx.serialization core version is too low, while the current Kotlin compiler plugin 1.7.22 requires
at
least 1.0-M1-SNAPSHOT. Please update your kotlinx.serialization runtime dependency.**

You need to suppress the warning by adding `@Suppress("PROVIDED_RUNTIME_TOO_LOW")` on the class.

```kotlin
@Suppress("PROVIDED_RUNTIME_TOO_LOW") // https://github.com/Kotlin/kotlinx.serialization/issues/993
@Serializable
data class MyConfiguration(
    @SerialName("server")
    override val server: MyServerConfiguration
) : IConfiguration
```

***Server class***

```kotlin
import com.github.rushyverse.api.RushyServer

suspend fun main(args: Array<String>) {
    MyServer(args.firstOrNull()).start()
}

class MyServer(private val configurationPath: String?) : RushyServer() {

    override suspend fun start() {
        start<MyConfiguration>(configurationPath) {
            // this = MyConfiguration
            // it = InstanceContainer
            // Configure your server here
        }
    }
}
```

# Configuration

The function `start` takes a configuration class as a parameter. So you need to define a configuration file in
the `resources` folder.
The configuration file should be named `server.conf` and use
this [template](https://github.com/Rushyverse/api/blob/main/src/test/resources/server.conf).

If in the working directory (where you launch the server) the configuration file will be created if it doesn't exist.
However, the world folder must be added manually.

_The method `start` takes a string as a parameter. This string is the path to the configuration file. If the string is
null, the configuration file will be searched in the working directory._

## Custom Hocon reader

Using
the [Hocon configuration reader](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/configuration/HoconConfigurationReader.kt)
it could be useful to add custom deserializers.

To do this, you can create your own instance of the reader with
specific [Hocon](https://github.com/Kotlin/kotlinx.serialization/blob/master/formats/hocon/src/main/kotlin/kotlinx/serialization/hocon/Hocon.kt)
instance.

````kotlin
import com.github.rushyverse.api.RushyServer
import com.github.rushyverse.api.configuration.HoconConfigurationReader
import com.github.rushyverse.api.configuration.IConfigurationReader
import com.github.rushyverse.api.serializer.PosSerializer
import kotlinx.serialization.hocon.Hocon
import kotlinx.serialization.modules.SerializersModule
import net.minestom.server.coordinate.Pos
import kotlin.reflect.KClass

fun main(args: Array<String>) {
    MyServer(args.firstOrNull()).start()
}

class MyServer(private val configuration: String?) : RushyServer() {

    override suspend fun start() {
        start<MyConfiguration>(configuration) {

        }
    }

    override suspend fun <T : Any> loadConfiguration(clazz: KClass<T>, configFile: String?): T {
        val file = IConfigurationReader.getOrCreateConfigurationFile(configFile)
        return HoconConfigurationReader(
            Hocon {
                serializersModule = SerializersModule {
                    contextual(Pos::class, PosSerializer)
                }
            }
        ).readConfigurationFile(clazz, file)
    }
}
````

## Custom configuration reader

By default,
a [Hocon configuration reader](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/configuration/HoconConfigurationReader.kt)
is used to read the configuration from a `.conf` file.

However, if you need to read another type of file, you can create your configuration reader and override the
method `loadConfiguration` in your server class.

```kotlin
import com.github.rushyverse.api.RushyServer

class MyServer : RushyServer() {

    override suspend fun <T : Any> loadConfiguration(clazz: KClass<T>, configFile: String?): T {
        // Load your configuration here
        return super.loadConfiguration(clazz, configFile)
    }
}
```

# Commands

In `API` class, the method `registerCommands` can be used to register
the [implemented commands](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/command)
from API.

```kotlin
import com.github.rushyverse.api.RushyServer

class MyServer : RushyServer() {

    override suspend fun start() {
        start<MyConfiguration> {
            API.registerCommands()
        }
    }
}
```

# Translation

The `RushyServer` class offers a method to
create [TranslationsProvider](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/translation/TranslationsProvider.kt)
instance
using [resource bundle files](https://github.com/Rushyverse/api/blob/main/src/main/resources/api.properties).

If you want, you can override the method `createTranslationsProvider` to create your instance
of `TranslationsProvider`.

```kotlin
import com.github.rushyverse.api.RushyServer

class MyServer : RushyServer() {

    override suspend fun start() {
        start<MyConfiguration>(configurationPath) {
            // Register "myBundle" resource bundle and the API resource bundle
            val translationsProvider = createTranslationsProvider(listOf(API.BUNDLE_API, "myBundle"))
            // Get the value of "myKey" for English language
            println(translationsProvider.translate("myKey", SupportedLanguage.ENGLISH.locale, "myBundle"))
            // Get the value of "myKey2" for English language with parameters
            println(
                translationsProvider.translate(
                    "myKey2",
                    SupportedLanguage.ENGLISH.locale,
                    "myBundle",
                    arrayOf("myValue")
                )
            )
        }
    }
}
```

# Suspend Command

The API provides functions to execute commands in a coroutine context.

```kotlin
import com.github.rushyverse.api.extension.addConditionalSyntaxSuspend
import com.github.rushyverse.api.extension.addSyntaxSuspend
import com.github.rushyverse.api.extension.setDefaultExecutorSuspend
import kotlinx.coroutines.delay
import net.minestom.server.command.builder.Command
import net.minestom.server.command.builder.arguments.ArgumentType
import net.minestom.server.entity.Player

class MyCommand : Command("mycommand") {

    init {
        setDefaultExecutorSuspend { sender, context ->
            sender.sendMessage("Hello initial thread ${Thread.currentThread().name}")
            delay(1000)
            sender.sendMessage("The thread is changed to ${Thread.currentThread().name}")
        }

        val argument = ArgumentType.String("argument")

        addSyntaxSuspend({ sender, context ->
            sender.sendMessage("Hello initial thread ${Thread.currentThread().name}")
            delay(1000)
            sender.sendMessage("The thread is changed to ${Thread.currentThread().name}")
        }, argument)

        val argumentInt = ArgumentType.Integer("argumentInt")

        addConditionalSyntaxSuspend({ sender, commandString ->
            sender is Player
        }, { sender, context ->
            sender.sendMessage("Hello initial thread ${Thread.currentThread().name}")
            delay(1000)
            sender.sendMessage("The thread is changed to ${Thread.currentThread().name}")
        }, argument, argumentInt)
    }
}
```

As you can see, the `setDefaultExecutorSuspend`, `addSyntaxSuspend` and `addConditionalSyntaxSuspend` methods are
extensions of the `Command` class.
These methods allow you to execute the command in a coroutine context if needed.

In the example above, the first `sender.sendMessage(...)` is executed in the thread used by Minestom to execute the
command.
However, when a suspend function is called, the next part of the code is executed in another thread.
You can define
the [CoroutineScope](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-scope/)
of the coroutine using the `coroutineScope`.
So, after the [delay](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/delay.html)
function, the thread is changed to the thread defined by the `coroutineScope`.

# Suspend Listener

The API provides functions to handle events in a coroutine context through the
class [EventListenerSuspend](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/listener/EventListenerSuspend.kt).

```kotlin
import com.github.rushyverse.api.listener.EventListenerSuspend
import kotlinx.coroutines.delay
import net.minestom.server.event.player.PlayerSpawnEvent

class PlayerSpawnListener : EventListenerSuspend<PlayerSpawnEvent>() {

    override fun eventType(): Class<PlayerSpawnEvent> {
        return PlayerSpawnEvent::class.java
    }

    override suspend fun runSuspend(event: PlayerSpawnEvent) {
        val player = event.player
        player.sendMessage("Hello initial thread ${Thread.currentThread().name}")
        delay(1000)
        player.sendMessage("The thread is changed to ${Thread.currentThread().name}")
    }
}
```

Like suspend command, the first `sender.sendMessage(...)` is executed in the thread used by Minestom to handle the
event.
After the [delay](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/delay.html)
function,
the thread is changed to the thread defined by the `coroutineScope` in the constructor
of [EventListenerSuspend](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/listener/EventListenerSuspend.kt).

**Note: The method `runSuspend` doesn't return a value because when the current thread change, the result of the
initial `run` method is expected,
so the class always returns EventListener.Result.SUCCESS.**

You can also add a new listener to the event bus using the `addSuspendListener` method.

```kotlin
MinecraftServer.getGlobalEventHandler().addListenerSuspend<PlayerSpawnEvent> {
    val player = event.player
    player.sendMessage("Hello initial thread ${Thread.currentThread().name}")
    delay(1000)
    player.sendMessage("The thread is changed to ${Thread.currentThread().name}")
}
```

# Acquirable

Minestom provides the [Acquirable API](https://wiki.minestom.net/thread-architecture/acquirable-api).
To simplify the use of these components, we provide some extensions.

```kotlin
import com.github.rushyverse.api.extension.acquirable

val player: Player = ...
player.acquirable // to retrieve the Acquirable instance
```

When you need to synchronize access to an entity, you can use the `sync` and `async` methods.

```kotlin
import com.github.rushyverse.api.extension.sync
import com.github.rushyverse.api.extension.async

val player: Player = ...
player.sync {
    // The acquirable instance is locked here
    // This code is executed in the current thread with the entity locked
    player.sendMessage("In sync ${Thread.currentThread().name}")
}

// The acquirable instance is unlocked here

player.async {
    // The acquirable instance is locked here
    // This code is executed in the thread defined by the scope sent in parameters (optional)
    player.sendMessage("In async ${Thread.currentThread().name}")
}
```

Sometimes, you work with a list of entities and you need to synchronize the access to all of them.

```kotlin
import com.github.rushyverse.api.extension.toAcquirables

val players: List<Player> = ...
val acquirables: AcquirableCollection<Player> = players.toAcquirables()
```

# Inventory

Extension functions have been added to create interaction with inventory and manage it. You can retrieve the
functions [here](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/extension/InventoryExt.kt).

To keep intact your inventory, you can lock it with the following method :

```kt
val inv = Inventory(InventoryType.CHEST_1_ROW, "Test")
inv.lockItemPositions()
```

**For all inventory extension functions, there is a `suspend` version. For this, you just have to add the
suffix _Suspend_ for each method.**

To create an interaction on a specific slot in the inventory, you can register
an [InventoryCondition](https://github.com/Minestom/Minestom/blob/4f05887f3293945dfa89d730dfa8ac166a7f415f/src/main/java/net/minestom/server/inventory/condition/InventoryCondition.java)
for a slot :

```kt
val inv = Inventory(InventoryType.CHEST_1_ROW, "Test")
inv.registerClickEventOnSlot(0) { player, clickedSlot, type, result ->
    player.sendMessage("Player has clicked on slot $clickedSlot")
}
```

To create an interaction on a specific item in the inventory, you can register
an [InventoryCondition](https://github.com/Minestom/Minestom/blob/4f05887f3293945dfa89d730dfa8ac166a7f415f/src/main/java/net/minestom/server/inventory/condition/InventoryCondition.java)
for an item :

```kt
val inv = Inventory(InventoryType.CHEST_1_ROW, "Test")
val item = ItemStack.of(Material.WHITE_BANNER)
inv.registerClickEventOnItem(item) { player, clickedSlot, type, result ->
    player.sendMessage("Player has clicked on the item $item")
}
```

By default, to check if the item is clicked, the `equals` method is used by the `identifier` parameter. However, you can
change the way to identify an item using
this [type](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/item/ItemComparator.kt).

You can use the method `addItemStack` or `setItemStack` to add an item and the click handler.

Each method adding a click handler returns a
custom [InventoryCondition](https://github.com/Minestom/Minestom/blob/4f05887f3293945dfa89d730dfa8ac166a7f415f/src/main/java/net/minestom/server/inventory/condition/InventoryCondition.java).
So, if you want to remove the handler, you can use the following method :

```kt
val inv = Inventory(InventoryType.CHEST_1_ROW, "Test")
val item = ItemStack.of(Material.WHITE_BANNER)
val condition = inv.setItemStack(0, item) { player, clickedSlot, type, result ->
    player.sendMessage("Player has clicked on the item $item")
}
inv.removeCondition(condition) // The click handler is removed
```

# Area

Sometimes, we must know if a player is entering or leaving an area. To allow that, we're providing several area types.

Each area is defined by
the [IArea](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/position/IArea.kt)
interface and has an attribute containing all entities in the area from the last update called.
An update should be made using the method `updateEntitiesInArea()`.

So you understand that the system doesn't check automatically the entities to know their positions.

For example, if you want to update the list of entities for each tick, you can listen to the tick event :

```kt
val area = CubeArea<Player>(it, Pos(0.0, 0.0, 0.0), Pos(10.0, 10.0, 10.0))
val globalEventHandler = MinecraftServer.getGlobalEventHandler()
globalEventHandler.addListener(InstanceTickEvent::class.java) {
    if (it.instance == area.instance) {
        val (added, removed) = area.updateEntitiesInArea()
        println("The following entities were entered: ${added.joinToString { entity -> entity.uuid.toString() }}")
        println("The following entities were out: ${removed.joinToString { entity -> entity.uuid.toString() }}")
        println("The following entities are in the area: ${area.entitiesInArea.joinToString { entity -> entity.uuid.toString() }}")
    }
}
```

An area takes an entity type. This allows you to filter the type of entity in the update method. If you only want to get
players, set `Player` as the dynamic type.

## Cube

The [CubeArea](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/position/CubeArea.kt)
allows managing people in a cube area with a minimum and maximum position in the instance.

```kt
import com.github.rushyverse.api.position.CubeArea

val area = CubeArea<Entity>(instance, Pos(0.0, 0.0, 0.0), Pos(10.0, 10.0, 10.0))
```

During the construction of the object, the order of positions in the constructor doesn't have importance. The instance
will create the minimum and maximum positions using the coordinates of both positions.

## Sphere

The [SphereArea](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/position/SphereArea.kt)
allows managing people in a sphere area based on a center position and radius.

```kt
import com.github.rushyverse.api.position.SphereArea

val area = SphereArea<Entity>(it, Pos(0.0, 0.0, 0.0), 5.0)
```

## Cylinder

The [CylinderArea](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/position/CylinderArea.kt)
allows managing people in a cylinder area based on a center position, a radius and a limit in the `y` coordinate.

```kt
import com.github.rushyverse.api.position.CylinderArea

val area = CylinderArea<Entity>(it, Pos(0.0, 0.0, 0.0), 5.0, 0.0..100.0)
```

## Multi-area

The [MultiArea](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/position/MultiArea.kt)
allows managing people through several areas.

```kt
import com.github.rushyverse.api.position.CubeArea
import com.github.rushyverse.api.position.CylinderArea
import com.github.rushyverse.api.position.MultiArea
import com.github.rushyverse.api.position.SphereArea

val cubeArea = CubeArea<Entity>(instance, Pos(0.0, 0.0, 0.0), Pos(10.0, 10.0, 10.0))
val sphereArea = SphereArea<Entity>(it, Pos(0.0, 0.0, 0.0), 5.0)
val cylinderArea = CylinderArea<Entity>(it, Pos(0.0, 0.0, 0.0), 5.0, 0.0..100.0)

val multiArea = MultiArea(mutableSetOf(cubeArea, sphereArea, cylinderArea))
```

You can change at any time the areas that are used by the methods : `addArea`, `removeArea` or `removeAllAreas`

# NPC

Although Minestom offers the FakePlayers, this object can be huge for your need and can only support the Player entity.
To resolve this problem, we defined
an [NPC entity](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/entity/NPCEntity.kt)
to have an NPC of any entity type.

## Trigger

Some triggers can be added to the NPC to make it more interactive.

### Click

You can add a click trigger to the NPC to make it interact with the player when he clicks on it.

To register a click trigger, you need to register an event node
from [NPCListenerBuilder](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/listener/NPCListenerBuilder.kt)
using the function `createEventNode()`.

````kotlin
import com.github.rushyverse.api.entity.NPCEntity
import net.minestom.server.MinecraftServer
import net.minestom.server.coordinate.Pos
import net.minestom.server.entity.EntityType
import net.minestom.server.event.player.PlayerEntityInteractEvent

val instance = MinecraftServer.getInstanceManager().getInstances().first()
val pos = Pos(0.0, 0.0, 0.0)

val npc = object : NPCEntity(
    type = EntityType.CREEPER,
    areaTrigger = null, // optional
    uuid = UUID.randomUUID() // optional
) {
    override fun onInteract(event: PlayerEntityInteractEvent) {
        val player = event.player
        player.sendMessage("Hello, ${player.username}!")
    }
}

npc.setInstance(instance).thenAccept {
    npc.refreshPosition(pos)
    npc.spawn()
}

// Add listener for interact event
MinecraftServer.getGlobalEventHandler().addChild(
    NPCListenerBuilder.createEventNode()
)
````

When a player clicks on the NPC, the function `onInteract()` will be called.

### Area

You can add an area trigger to the NPC to make it interact with the player when he enters or leaves the area.

The area is defined in the constructor of the NPC entity. For all the available areas, see the Area section.

The update of the area is done each tick (when the entity is updated).

````kotlin
import com.github.rushyverse.api.entity.NPCEntity
import com.github.rushyverse.api.position.SphereArea
import net.minestom.server.MinecraftServer
import net.minestom.server.coordinate.Pos
import net.minestom.server.entity.EntityType
import net.minestom.server.entity.Player
import java.util.*

val instance = MinecraftServer.getInstanceManager().getInstances().first()
val pos = Pos(0.0, 0.0, 0.0)

val npc = object : NPCEntity(
    type = EntityType.ZOMBIE,
    areaTrigger = SphereArea(instance, pos, 10.0)
) {
    override fun onEnterArea(player: Player) {
        player.sendMessage("You entered the area!")
    }

    override fun onLeaveArea(player: Player) {
        player.sendMessage("You left the area!")
    }
}

npc.setInstance(instance).thenAccept {
    npc.refreshPosition(pos)
    npc.spawn()
}
````

## Utility functions

### Look at the nearest player

You can make the NPC look at the nearest player using the function `lookNearestPlayer()`.

However, this function is not called automatically and needs an area trigger to work.

With each call to `lookNearestPlayer()` the function will select the nearest player in the area and will look at the NPC at him.

````kotlin
import com.github.rushyverse.api.entity.NPCEntity
import com.github.rushyverse.api.position.SphereArea
import net.minestom.server.MinecraftServer
import net.minestom.server.coordinate.Pos
import net.minestom.server.entity.EntityType
import net.minestom.server.entity.Player
import java.util.*

val instance = MinecraftServer.getInstanceManager().getInstances().first()
val pos = Pos(0.0, 0.0, 0.0)

val npc = object : NPCEntity(
    type = EntityType.CAT,
    areaTrigger = SphereArea(instance, pos, 10.0)
) {
    override fun tick(time: Long) {
        super.tick(time)
        // Will look at the nearest player
        lookNearestPlayer()
    }
}

npc.setInstance(instance).thenAccept {
    npc.refreshPosition(pos)
    npc.spawn()
}
````

## Player NPC

You can also create an NPC that is similar to a player.
A Player NPC entity needs more information than a normal NPC entity.

* The `name` parameter is used to set the name of the NPC.
* The `properties` parameter is used to set the skin of the NPC (or other properties).
* The `inTabList` parameter is used to set if the NPC is visible in the tab list.

````kotlin
import com.github.rushyverse.api.entity.PlayerNPCEntity
import net.minestom.server.MinecraftServer
import net.minestom.server.coordinate.Pos
import java.util.*

val instance = MinecraftServer.getInstanceManager().getInstances().first()
val pos = Pos(0.0, 0.0, 0.0)

val npc = PlayerNPCEntity(
    name = "My_Player_NPC",
    properties = emptyList(), // optional
    areaTrigger = null, // optional
    uuid = UUID.randomUUID(), // optional
    inTabList = false  // optional
)

npc.setInstance(instance).thenAccept {
    npc.refreshPosition(pos)
    npc.spawn()
}
````

A Player NPC entity is also an NPCEntity, so you can use the same functions as an NPCEntity.

Here is an example of a Player NPC entity with a skin.

````kotlin
import com.github.rushyverse.api.entity.PlayerNPCEntity
import com.github.rushyverse.api.extension.AddPlayerTextureProperty
import net.minestom.server.MinecraftServer
import net.minestom.server.coordinate.Pos
import net.minestom.server.entity.PlayerSkin
import java.util.*

val playerSkin = PlayerSkin.fromUsername("Notch")!!

val instance = MinecraftServer.getInstanceManager().getInstances().first()
val pos = Pos(0.0, 0.0, 0.0)

val npc = PlayerNPCEntity(
    name = "My_Player_NPC",
    properties = listOf(
        AddPlayerTextureProperty(playerSkin.textures(), playerSkin.signature()),
    )
)

npc.setInstance(instance).thenAccept {
    npc.refreshPosition(pos)
    npc.spawn()
}
````

# Image

If you need to display an image in the world, you can
use [MapImage](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/image/MapImage.kt).

The image is displayed on item frames. **One item frame = 128x128 pixels**. So, if you want to display an image on 4
item frames, the resolution of the image must be 256x256 pixels.

## How work

The object has two principal functions :

- `loadImageAsPackets` should be called first to load the image's data.
  Will load a list of packets that can be sent to the player.

- `createItemFrames` should be called after the loading of the image's data.
  Will create the item frames on the world to display the image.

````kotlin
import com.github.rushyverse.api.image.MapImage
import net.minestom.server.MinecraftServer
import net.minestom.server.coordinate.Pos
import net.minestom.server.entity.metadata.other.ItemFrameMeta
import java.io.File
import javax.imageio.ImageIO

val instance = MinecraftServer.getInstanceManager().instances.first()
val pos = Pos(0.0, 150.0, 0.0)
val orientation = ItemFrameMeta.Orientation.NORTH
val image = ImageIO.read(File("file.png"))

val mapImage = MapImage()
mapImage.loadImageAsPackets(image)
mapImage.createItemFrames(instance, pos, orientation)
````

With
your [MapImage](https://github.com/Rushyverse/api/blob/main/src/main/kotlin/com/github/rushyverse/api/image/MapImage.kt)
instance,
you will be able to get the packets to send to the player and the item frames created.

Also, to simplify the loading of the image's data, you can use the function `loadImageAsPacketsFromResources` with a
file path based on the resources folder, or the function `loadImageAsPacketsFromInputStream` with an `InputStream`.