---
outline: deep
---

# Player skins

Some minigames may want to temporarily change the skin of a player for the current session.
The `SkinManager` provides a way to do exactly that by modifying the player profile.
If a skin is changed, all players will see the set skin for the player, as if it was their real skin.
This applies even for the player themselves in first-person view.

## Setting up the skin manager

For minigames, you can use `SkinManager.setup(gameHandle)` to automatically create and set up a `SkinManager`:

```kotlin
val skinManager = SkinManager.setup(gameHandle)
```

This automatically initializes the `SkinManager` instance, as well as wiring up the cleanup for when the game ends.

If players should have their own skin as soon as the winner is determined (i.e. on "game over"), hook into your `winManager`:

```kotlin
winManager.addListener(skinManager::destroy)
```

::: info
Create only one `SkinManager` per minigame and pass it to everything that needs it, such as [kits](/develop/developing-minigames/kits.md).
:::

## Changing skins

The `SkinManager` provides the following methods:

- `setSkin(player, skin)` changes the skin of a player. Does nothing if the player already has that skin
- `resetSkin(player)` restores the original skin of a player
- `getSkin(player)` returns the skin set by this manager, or `null` if the player has their own skin
- `destroy()` restores the original skin of every player

Skins are represented by a `SignedSkin`, which consists of a base64 encoded texture `value` and a `signature` created by Mojang.

::: warning
Clients reject unsigned skins on other players.
A texture id or URL, as used for player heads, is therefore not enough.
You can quickly acquire a signature for a skin file using a service like [MineSkin](https://mineskin.org/).
:::

## Skin Registry

While you can directly hardcode skins by creating `SignedSkin`s directly, it may be a good idea to make them data driven using Minecraft's registry system.
This way the can easily be extended or modified by other mods or data packs.

For this reason, arcade party introduces a custom dynamic registry for skins: `ap2:skin`.

To add a skin, just create a new JSON file in your minigame `resources/` folder:

```
src/main/resources/data/ap2/ap2/skin/<name>.json
```

The first `ap2` is the namespace of the skin, the second one belongs to the name of the registry (vanilla + Fabric convention).

For example, the file `data/ap2/ap2/skin/shadow_demon.json` defines the skin `ap2:shadow_demon`:

```json
{
  "value": "ewogICJ0aW1lc3RhbXAiIDog...",
  "signature": "nOPqRjMgVis5RNC6VNV/oXuh...",
  "_comment": "https://minesk.in/62c950e6412e448692ad955b9166b89c"
}
```

- `value`: the base64 encoded textures payload
- `signature`: the base64 encoded signature of the value

Other fields, such as `_comment`, are ignored.
It is good practice to use one to note where the skin came from, but entirely optional.

If you don't have a signature for a skin, you can upload it to [MineSkin](https://mineskin.org/) and copy both from the result.
Make sure to copy them completely and unmodified, otherwise the signature is invalid.

::: info
Dynamic registries are loaded on server start.
Restart the server after adding or changing a skin, `/reload` is usually not enough.
:::

### Using a defined skin

Create a `ResourceKey` for the skin and look it up in the registry:

```kotlin
val SHADOW_DEMON: ResourceKey<SignedSkin> = ResourceKey.create(
    ApRegistries.SKIN,
    ApConstants.identifier("shadow_demon")
)
```

```kotlin
val skin = level.registryAccess()
    .lookupOrThrow(ApRegistries.SKIN)
    .getValueOrThrow(SHADOW_DEMON)

skinManager.setSkin(player, skin)
```

### Using a skin as player head

`SignedSkin.asPlayerHead()` converts a skin to a `PlayerHead`, so the same skin can also be used as an item.
It returns `null` if the skin value contains no supported texture URL.

We also provide an extension for `PlayerHead?`, in order to convert a nullable player head to an `ItemStack`, falling back to the default Steve skin if `null`:

```kotlin
val stack = skin.asPlayerHead().createStackOrDefaultSkin()
```

## Copying the skin of another player

`SignedSkin.of(profile)` extracts the skin from a game profile.
This can be used to give a player the skin of another player:

```kotlin
SignedSkin.of(targetPlayer.gameProfile)?.let { skin ->
    skinManager.setSkin(player, skin)
}
```

The result is `null` if the profile has no signed skin, for example when the server is running in offline mode.

As the original profile is never modified, this always yields the original skin of the target player.
If you want to copy the custom skin of a player instead, use `skinManager.getSkin(targetPlayer)`.

## Example: a kit with a skin

The `ShadowDemonKit` from the Dragons minigame changes the skin of the player while the kit is equipped.

Simplified, it looks like this:

```kotlin
class ShadowDemonKit(
    handle: KitHandle,
    private val skinManager: SkinManager,
) : SingleItemKit(handle, ID, Items.ECHO_SHARD, 1) {

    override fun equip(player: ServerPlayer, options: KitOptions) {
        super.equip(player, options)

        val skin = handle.registries.lookupOrThrow(ApRegistries.SKIN)
            .getValueOrThrow(SHADOW_DEMON)

        skinManager.setSkin(player, skin)
    }

    override fun unequip(player: ServerPlayer, options: KitOptions) {
        super.unequip(player, options)

        skinManager.resetSkin(player)
    }
}
```

## How it works under the hood

Clients receive the skin of a player as part of the profile in the player info packet.
The `SkinManager` uses the [`PlayerInfoProfileCallback`](/develop/misc/hook-list.md#core-hooks) hook to replace the textures in the profile that is sent.
Players who joins later will also see the custom skin.

Clients do not update the skin of players that are already loaded.
When a skin is changed, the manager therefore performs these steps:

1. removes the player entity for everyone who is tracking it
2. removes the player from the player list and adds them again with the new profile
3. spawns the player entity again
4. makes the player's own client respawn in the same level, then sends state such as abilities, effects etc. again.

This has some side effects for the player whose skin is changed:

- an open menu is closed
- the item currently being used, such as a drawn bow, is no longer used

Therefore, avoid changing skins frequently, for example every tick.
