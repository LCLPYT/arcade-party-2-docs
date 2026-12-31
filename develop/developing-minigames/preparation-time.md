---
outline: deep
---

# Preparation time

Between teleporting the players to the map and the actual start of the game, there is a short preparation time.
This time is needed because some players may be on a slower connection and need more time to load the world.

For some reason, players also load longer on the vanilla server, the more players are online.
This is why the preparation time actually scales with the player count using the following formula:

$$ t_{\text{prepare}} = 5\,\text{s} + 0.5\,\text{s} \cdot n_{\text{players}} $$

Some minigames may need to extend the preparation time, for example to let players choose a kit.

## The start sequence

Minigame instances with a map go through these steps when they are started:

1. Players are teleported to the map
2. `prepare()` is called
3. `configureStartup(sequence)` is called, where the start sequence can be customized
4. The initial delay passes. During the last three seconds, a countdown is shown
5. Phases registered with [`beforeGo`](#running-logic-before-the-game-starts) are run
6. The "go" title is shown and `go()` is called

## Extending the preparation time

Override `configureStartup()` in your minigame instance and add the additional time to `sequence.extraDelay`:

```kotlin
override fun configureStartup(sequence: GameStartSequence) {
    sequence.extraDelay += 10.seconds

    super.configureStartup(sequence)
}
```

For example, with 8 participants, this would start the game after $5 + 0.5 \cdot 8 + 10 = 19$ seconds.

Use `+=` instead of `=`, so that extra time added elsewhere, e.g. by a parent class, is kept.

::: warning
Always call `super.configureStartup(sequence)`.
Base classes such as `EliminationGameInstance` register their own startup logic there.
:::

The total delay, including the extra delay added so far, is available as `sequence.initialDelay`.

## Example: kit selection time

Minigames with [kits](/develop/developing-minigames/kits.md) usually give players some extra time to choose a kit.
Simplified, this is how the Dragon Escape minigame does it:

```kotlin
override fun prepare() {
    kitHandler.setup()
}

override fun configureStartup(sequence: GameStartSequence) {
    val delay = KitHandler.DEFAULT_TIMER_DURATION
    kitHandler.startKitSelectionTimer(this, delay + sequence.initialDelay)
    sequence.extraDelay += delay

    super.configureStartup(sequence)
}

override fun go() {
    kitHandler.disableKitChanger()
    kitHandler.enableItemUsage()
}
```

There are two separate things happening in `configureStartup()`:

- `startKitSelectionTimer(...)` shows a [boss bar timer](/develop/developing-minigames/boss-bar-timers.md) with the remaining time. It does not delay the start of the game and is purely visual
- `sequence.extraDelay += delay` actually postpones the start of the game

Players can already choose a kit during the default delay.
Therefore, the timer runs for the whole preparation time: $t_{\text{delay}} + t_{\text{initialDelay}}$ and ends at the same time as the countdown.

::: warning
The order is important here, because `sequence.initialDelay` includes the extra delay.
If `extraDelay` was increased first, `delay` would be counted twice and the timer would continue after the game has started.
In that case, you would have to pass only `sequence.initialDelay` as duration.
:::

::: info
If fewer than two kits are registered, `startKitSelectionTimer` does not show a timer, but the extra delay still applies.
If the number of kits can vary in your minigame, only add the delay when there is something to choose:

```kotlin
if (kitHandler.manager.kits.size >= 2) {
    sequence.extraDelay += delay
}
```

:::

## Running logic during the countdown

Use `duringCountdown` for something that should be active for the whole initial delay, including the extra delay.
The task is started when the delay begins and has to return an `AutoCloseable`, which is closed when the countdown is over:

```kotlin
override fun configureStartup(sequence: GameStartSequence) {
    sequence.duringCountdown {
        val display = showInstructions()

        AutoCloseable { display.remove() }
    }

    super.configureStartup(sequence)
}
```

For example, the Eggventure minigame uses this to show a tutorial before the game starts.
This does not extend the preparation time by itself; combine it with `extraDelay` if more time is needed.

## Running logic before the game starts

Sometimes, you may want to run logic after the preparation time, just before `go()` is called.
We therefore provide a middleware-stack-like pipeline with `beforeGo`, which you can use for this matter:

```kotlin
override fun configureStartup(sequence: GameStartSequence) {
    sequence.beforeGo { next ->
        createTimer(translate("discuss"), 20.seconds).whenDone(next)
    }

    super.configureStartup(sequence)
}
```

Multiple phases are run one after another, in the order they were registered.

::: warning
Make sure that `next.run()` is always called eventually, and only once.
Otherwise, the game never starts, or starts multiple times.
:::

Register your phases before calling `super.configureStartup(sequence)`.

## Which one to use

| Goal                                             | Use                                  |
|--------------------------------------------------|--------------------------------------|
| Give players a fixed amount of additional time   | `sequence.extraDelay += duration`    |
| Do something while players are waiting           | `sequence.duringCountdown { ... }`   |
| Delay the start until something has finished     | `sequence.beforeGo { next -> ... }`  |
