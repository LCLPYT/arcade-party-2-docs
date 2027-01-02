# Terminology

## Arcade Party Mode

An Arcade Party "mode" is the surrounding game logic beyond the scope of minigames.
It acts sort of like a "shell" around the minigames.
The mode decides when to start a minigame and receives the minigame results after they are completed.

### Default mode

One example of an Arcade Party mode is the "default mode", which puts the players in a waiting lobby between minigames.
Each time a minigame is completed, players are granted points depending on their placement:

| Minigame placement | Granted points |
|--------------------|----------------|
| Ranked #1          | + 3 points     |
| Ranked #2          | + 2 points     |
| Ranked #3          | + 1 points     |
| Ranked #4 or worse | no points      |

### Other modes

At the time of writing, there exists only the "default" mode.

However, there are plans to create alternative modes, such as a team mode, where players compete in overall teams.

Another planned mode is a Mario-Party-like board game mode where players need to roll dice in order to progress on a board.
In between the dice-throws, minigames are played.
Depending on the player placement in the minigames, dice with higher values are given to the players for the next round.

## Minigames

A minigame is a self-contained game that can be started by the current Arcade Party mode.
Minigames are always played in a separate world / dimension.
Most minigames have a fixed set of predefined maps, that the minigame can be played on.
However, there are also minigames where the map is randomly generated each time.

In theory, minigames can have arbitrary logic an can be arbitrarily long.
The only requirement is that the game completes on some condition, giving participating players a ranking afterward.

## Maps / Game Maps

Maps are pre-built Minecraft worlds that a minigame is played on.
They are also sometimes referred to as "game maps".

Maps are stored in an [AssetRepository](#assetrepository).

## AssetRepository

An asset repository is a plain file tree that stores versioned assets, which can be accessed from the local file system or over HTTP.
It is provided by the [gaco](https://github.com/LCLPYT/gaco) library.
The full format is described in the [asset repository specification](https://github.com/LCLPYT/gaco/blob/26.4/gaco-asset-repo/docs/asset-repo.md).

The most important concepts are:

- **Assets** are identified by their path within the repository, e.g. `ap2/spleef/arena`
- **Versions** of an asset are defined in its `asset.yml` file and can have constraints, e.g. on the Minecraft version.
  The files of a version are stored in a subdirectory starting with `@`, e.g. `ap2/spleef/arena/@26.1.0.0/`.
  The highest version with matching constraints is used
- **Listings** are special assets that refer to other assets using an `index.yml` file
  For example, the listing `ap2/spleef` defines which maps are available for Spleef

Multiple repositories can be used at the same time.
Listings from all repositories are merged.
If multiple repositories provide the same asset, the highest matching version is used.

Files from remote repositories are cached, so that subsequent requests to the same assets are fast.

Asset repositories are used for the following features in arcade-party-2:

- minigame maps, configured in `run/config/ap2/maps.yml`
- note block songs, configured in `run/config/ap2/songs.yml`

The config files are created with default values when the server is started for the first time.
For local development, `run/config/ap2/maps.yml` may be adjusted to look like this:

```yaml
version: 1
repositories:
  - id: local
    uri: assets/release/maps
  - id: release
    uri: https://assets.lclpnet.work/v1/assets/release/maps/
```

Local paths are relative to the `run` directory.
If multiple repositories provide the same version of an asset, the repository defined first is preferred.
`songs.yml` has the same format.

For local development, create the directory `run/assets/release/maps` to add maps.
If you want to get your minigame merged, please be sure to include required assets for the minigame in order to get them upstreamed.

## MapSchema

Minigames can opt-into using a `MapSchema` for the maps of the game.
A map schema is just a data class that defines some properties that the map must define.

Map schema definitions can be exported as JSON files using the `:runGenResources` Gradle task.
Exported definitions can be found in `run/generated/map_schemas`.

The [game-map-utils mod](https://github.com/LCLPYT/game-map-utils) may then be installed on a client or server in order to bind a map schema to a map.
In-game, press 'g' in the map you would like to bind the schema for to open the map editor menu.
Under 'Map Schema', select your newly exported map schema.
You can then fill out the required properties using the map editor.
When exporting the map using the included export tool of the map editor, the map schema JSON file will be exported along with the map.

This system allows for visualization of some positional map properties and is generally more user-friendly than regular map properties.

