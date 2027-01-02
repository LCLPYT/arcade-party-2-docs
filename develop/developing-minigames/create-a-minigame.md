---
outline: deep
---

# Create a minigame
This teaches you what steps you need to follow in order to add a new [minigame](/develop/basics/minigames.md).

> **Note**: There is a [Python script](/develop/developing-minigames/minigame-setup-script.md) available that automates the setup process described in this chapter.
> It is still recommended to read this chapter in order to get a better understanding on how minigames work.

## Setting up a new minigame manually
In the following, the placeholder `<your_minigame>` represents the id of the minigame you want to implement.
When implementing this, replace the placeholder with your desired minigame id in the appropriate case.

For example, if you want to create a minigame named "Bow Spleef":
- `<your_minigame>` -> `bow_spleef`
- `<YourMinigame>` -> `BowSpleef`

### Creating a Gradle subproject
First, you'll need a new Gradle subproject.
For that, just create a new directory `src/minigames/<your_minigame>`.

Second, create a minimal buildscript file `src/minigames/<your_minigame>/build.gradle.kts`:
```
plugins {
    alias(libs.plugins.kotlin.jvm)
}

val javaVersion = libs.versions.java.get().toInt()

kotlin {
    jvmToolchain(javaVersion)
}
```

This configures the new subproject to use Kotlin.
You could also use other JVM languages, such as Java, Scala or Groovy, however this projects tries to target Kotlin as main language.

Finally, register your minigame in `settings.gradle`:
```
def minigames = [
    ...
    "<your_minigame>"
]
```

If you refresh the Gradle project with IntelliJ, everything should now be set up.

### Creating the minigame class
The minigame class serves as an identifier for your minigame.
It provides some information about the id of your minigame, when it can be played and how it is created.

At this point, you should consider if your minigame should use [prebuilt maps](/develop/basics/terminology.md#maps--game-maps) or if it should be played on randomly generated worlds.
For this guide, let's assume you want to use maps.
If you want to implement a minigame without maps, please read [this chapter](/develop/developing-minigames/minigames-without-maps.md).

Create the directory `src/minigames/<your_minigame>/src/main/kotlin/work/lclpnet/ap2/<your_game>`.
In that directory, create a Kotlin class `<YourMinigame>MiniGame` with the following content:

```kotlin
package work.lclpnet.ap2.<your_minigame>

class <YourMinigame>MiniGame : MiniGame {
    override val id = ApConstants.identifier("<your_minigame>")
    override val type = GameType.FFA
    override val author = ApConstants.PERSON_<...your name constant>
    override fun getIcon(manager: RegistryAccess): ItemStack = ItemStack(Items.WOODEN_SWORD)
    override fun canBeFinale(context: GameStartContext): Boolean = true
    override fun canBePlayed(context: GameStartContext): Boolean = true
    override fun createFactory(): MiniGameFactory = MapLevelGameFactory(::<YourMinigame>Instance)
}
```

The id should be unique among all minigames and should match the package name.

The type determines classifies if the minigame is free-for-all if it is a team game.
This is used by the [game mode](/develop/basics/terminology.md#arcade-party-mode) to determine which games are played.

The author is a reference to a person using the [configuration data container](/develop/misc/configuration-data-container.md) and is used to credit the developer when the game is announced.
If you don't have a name constant yet, create one for yourself.
You can either just hardcode your name as string, or use a reference (denoted with an `@` symbol followed by a key to look up in `configuration.json`).

The icon is shown in the minigame voting screen, as well as in the admin minigame picker.
Please note that colored and copper items are grouped in the `Items` class, e.g. `Items.WOOL.red()` or `Items.COPPER_DOOR.waxed().exposed()`.

`canBeFinale()` determines if this game can be played as the final round of a party in case of a draw.
Minigames returning true from this function are required to determine a definite ranking of players. I.e. only one player can win.

`canBePlayed()` determines if a minigame can be started at a given time.
This can be used, for example, to impose player count constraints, e.g. for team games.

Finally, the `createFactory()` function creates a [minigame factory](/develop/developing-minigames/minigame-factory.md) that is used to create an [instance](/develop/basics/minigames.md#minigameinstance-class) of the game.
In this case, the most commonly used shared factory is used: `MapLevelGameFactory`.
This predefined factory chooses a random available map and creates a Minecraft level (aka world / dimension) for it.
The factory needs a function argument that actually creates the minigame instance, given the level and map (in this case the shorthand `::<YourMinigame>Instance` does the job).

Currently, the `<YourMinigame>Instance` class doesn't exist yet, but we'll create it soon.

### Create a Fabric entrypoint with `fabric.mod.json`
Minigames are discovered using [Fabric entrypoints](https://docs.fabricmc.net/develop/loader/fabric-mod-json#entrypoints).
To register an entrypoint for the minigame, create one in `src/minigames/<your_minigame>/src/main/resources/fabric.mod.json`:
```json
{
  "schemaVersion": 1,
  "id": "ap2-minigame-<your-minigame>",
  "version": "${version}",
  "authors": [
    "<your name>"
  ],
  "license": "AGPL-3.0",
  "environment": "server",
  "entrypoints": {
    "ap2:minigame": [
      {
        "adapter": "kotlin",
        "value": "work.lclpnet.ap2.<your_minigame>.<YourMinigame>MiniGame"
      }
    ]
  },
  "depends": {
    "ap2-lib": "*",
    "fabric-language-kotlin": "*"
  },
  "custom": {
    "timestamp": <current unix timestamp in seconds>,
    "modmenu": {
      "parent": "ap2-minigames"
    }
  }
}
```

As you can see, the `<YourMinigame>MiniGame` class that was just created is registered as an entrypoint for `ap2:minigame`.

The `timestamp` property under `custom` should be a unix timestamp in seconds.
It is used to sort the minigame in the minigame list when sorting by date.

If you are on Linux / macOS, you can obtain the current unix time using:
```bash
date +%s
```

Otherwise, you can also use [this website](https://www.unixtimestamp.com/).

### Create the minigame instance class

The minigame instance class is the place where your game logic lives.
Depending on the [type of game you want to implement](/develop/basics/minigames.md#common-base-classes), you should choose one of the following approaches:

| Type of minigme           | Traits                                                               | Approach to take                                                              |
|---------------------------|----------------------------------------------------------------------|-------------------------------------------------------------------------------|
| FFA minigame              | no teams, manual win condition (e.g. a timer)                        | [Creating an FFA minigame](#creating-an-ffa-minigame)                         |
| FFA elimination minigame  | players can be eliminated, last player remaining wins                | [Creating an FFA elimination minigame](#creating-an-ffa-elimination-minigame) |
| Team minigame             | players are put into teams, teams win together, manual win condition | [Creating a team minigame](#creating-a-team-minigame)                         |
| Team elimination minigame | elimination minigame, but with teams, last team remaining wins       | [Creating a team elimination minigame](#creating-a-team-elimination-minigame) |

Those approaches only apply for minigames with [maps](/develop/basics/terminology.md#maps--game-maps).
For minigames without maps, please read [this chapter](/develop/developing-minigames/minigames-without-maps.md).

#### Creating an FFA Minigame

An FFA minigame is a common type of minigame.
With this type of minigame, the implementation has to implement a game flow including win logic or game completion logic.
The completion logic might be something like a timer or some goal that players have to reach.
The commonly used base class used for such minigames is `FFAGameInstance`.

A basic minigame instance without any logic looks like this:

```kotlin
package work.lclpnet.ap2.<your_minigame>

class <YourMinigame>Instance(gameHandle: MiniGameHandle, level: ServerLevel, map: GameMap) : FFAGameInstance(gameHandle, level, map) {

    override val data = useDataContainer(::IntScoreDataContainer)
    
    override fun prepare() {
        // called when players are teleported to the map
        // some pre-game setup should be done here
    }

    override fun go() {
        // called once the initial delay and countdown is over
    }
}
```

Each FFA minigame has to call `winManager.complete()` eventually.
The `winManager` property is defined in the parent class `FFAGameInstance` and handles the winner detection, player ranking logic and starts the win sequence.

Players will be ranked according to their placement determined by the `data` container.
In this case, an `IntScoreDataContainer` is used, which gives every player an integer as score.
By default, every player has the score zero, and higher scores are ranked higher.

For the full list of available containers and how to use them, see [Data containers](/develop/developing-minigames/data-containers.md).

Please continue with [creating a map](#create-a-minigame-map).

#### Creating an FFA Elimination Minigame

An FFA elimination minigame is a common type of minigame where players can be eliminated.
Once a player has been eliminated, they become spectators for the rest of that minigame.

When all players but one have been eliminated, that last remaining player wins the minigame automatically.

A basic minigame instance without any logic looks like this:

```kotlin
package work.lclpnet.ap2.<your_minigame>

import net.minecraft.server.level.ServerLevel
import work.lclpnet.ap2.game.MiniGameHandle
import work.lclpnet.ap2.game.base.EliminationGameInstance
import work.lclpnet.game.map.GameMap

class TestGameInstance(gameHandle: MiniGameHandle, level: ServerLevel, map: GameMap) : EliminationGameInstance(gameHandle, level, map) {

    override fun prepare() {
        // called when players are teleported to the map
        // some pre-game setup should be done here
    }

    override fun go() {
        // called once the initial delay and countdown is over
    }
}
```

Once a player should be eliminated, call `eliminate(ServerPlayer)` or one of the variations defined in the parent class `EliminationGameInstance`.

To eliminate multiple players simultaneously (and give them the same rank), use `eliminateAll(Iterable<ServerPlayer>)`.

Please continue with [creating a map](#create-a-minigame-map).

#### Creating a Team Minigame
Coming soon

#### Creating a Team Elimination Minigame
Coming soon

### Create a minigame map
If your minigame uses [maps](/develop/basics/terminology.md#maps--game-maps), you need to define at least one map in order to play the game.

Minigame maps are managed using [Asset Repositories](/develop/basics/terminology.md#assetrepository).
By default, Arcade Party 2 defines a remote map repository.
To create a new map, start by adding it to a local asset repository.

To do that, create the folder `run/assets/release/maps` and add it to the repositories in `run/config/ap2/maps.yml`:
```yaml
version: 1
repositories:
  - id: local
    uri: assets/release/maps
  - id: release
    uri: https://assets.lclpnet.work/v1/assets/release/maps/
```

In the end, the files for your minigame should be structured like this:
```
run/assets/release/maps/ap2/<your_minigame>/
├── asset.yml                  # versions of the map listing
├── @1/
│   └── index.yml              # map listing, version 1
└── my_map/
    ├── asset.yml              # versions of the map
    └── @26.4.1.0/
        ├── map.yml            # map properties
        └── <your_minigame>_my_map-26.4.1.0.tar.zstd
```

#### Map listing
When Arcade Party starts your game, it starts by looking up all the available maps for the game.
This is done using the listing asset `ap2/<your_minigame>`.

Create `run/assets/release/maps/ap2/<your_minigame>/asset.yml` to define the first version of the listing:
```yaml
versions:
  - id: 1
```

Next, create the actual listing in `run/assets/release/maps/ap2/<your_minigame>/@1/index.yml`:
```yaml
items:
  - asset: ap2/<your_minigame>/my_map
    properties:
      name: My Map
      name-translated:
        de_de: Meine Map
      icon: minecraft:diamond
      authors: ["@person.lclp"]
```

Every item refers to a map by its full asset path.
Technically, only `asset` is required, but the properties in the example are commonly used by Arcade Party 2.

#### Map versions
Create `run/assets/release/maps/ap2/<your_minigame>/my_map/asset.yml` to define the available versions of the map:
```yaml
versions:
  - id: 26.4.1.0
    depends:
      minecraft: ">=26.4.1"
```

By convention, the version id of a map is the Minecraft version it was made for, plus a fourth number.
Increase the fourth number if you release a new version of the map for the same Minecraft version.

The `depends` property defines which Minecraft versions the map version is compatible with.
If there are multiple compatible versions, the highest one is used.

#### Map properties
Each version has its own directory, which is named after the version id with a leading `@`.
In that directory, the `map.yml` file contains the map properties and identifies the actual Minecraft save file of the map.
This is a minimal example of `run/assets/release/maps/ap2/<your_minigame>/my_map/@26.4.1.0/map.yml`:

```yaml
source: <your_minigame>_my_map-26.4.1.0.tar.zstd
spawn: [0, 64, 0]
```

The `source` property is the name of the map save file, which is located in the same directory.
The `spawn` property defines the default in-game position where players should be teleported when they are moved to that world.
It can be omitted if the spawn is defined in the world itself, using the map editor of the [game-map-utils mod](https://github.com/LCLPYT/game-map-utils).

#### Map save file
Supported save formats include:
- .tar.zstd files (recommended)
- .tar.xz files
- .tar.gz files
- .tar files
- .zip files

Plain directories are not supported.

The archive should contain the plain Minecraft dimension files, either directly or inside a single directory.
For example, you can pack a dimension directory like this:
```bash
tar --zstd -cf <your_minigame>_my_map-26.4.1.0.tar.zstd -C <parent directory> <dimension directory>
```

The content of the archive should look similar to this:
```
❯ tar tf <your_minigame>_my_map-26.4.1.0.tar.zstd
my_map/
my_map/data/
my_map/data/minecraft/
my_map/data/minecraft/weather.dat
my_map/data/minecraft/world_gen_settings.dat
my_map/data/minecraft/game_rules.dat
my_map/data/minecraft/world_border.dat
my_map/level.dat
my_map/entities/
my_map/entities/r.0.0.mca
my_map/poi/
my_map/poi/r.0.0.mca
my_map/region/
my_map/region/r.0.0.mca
```

> **Please note**: since Minecraft 26.1, map archives need to contain kibu-world-api compatible dimensions.
> If you want to convert a Minecraft world save to a dimension, please read the [kibu-world-api documentation](https://github.com/LCLPYT/kibu-world-api#converting-a-world-to-a-dimension).
> You can use the [script provided by kibu-world-api](https://github.com/LCLPYT/kibu-world-api#using-the-provided-scripts) to automate this process.

### Testing the setup
Once you created a Gradle subproject, a minigame definition class, a `fabric.mod.json`, a minigame instance class and a map for your minigame, you are now ready to test your setup.

For this, start a development server as described in [this chapter](/develop/running-the-server.md) about the matter.

When starting the development server for the first time, you should make yourself a server operator.
Just type the following command into the stdin / terminal of the server:
```
op <your minecraft username>
```

Once you join the server you should now have special items to manage the game.

You should see your new game in the minigame voting screen in the lobby, or in the admin minigame selector within a party.
Select your game from either the minigame voting screen and start the game, or switch the next minigame to your new minigame during the preparation phase.

If you did everything right, you should be teleported to your new minigame map.
Should you remain in the lobby, please inspect the console output or `run/logs/debug.log` for any errors.

When everything is working, you can start [implementing your actual game logic](/develop/developing-minigames/minigame-logic.md).