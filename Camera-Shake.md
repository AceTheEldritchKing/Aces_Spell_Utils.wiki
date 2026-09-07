# Camera Shake

Swings every nearby player's camera, hardest at the epicentre and fading with distance. It is a standalone
system, so you can use it on its own or let a [dome](04-Domes.md) fire one for you.

```java
ShakeHandler.trigger(level, pos, ShakeConfig.of(24.0F, 1.6F, 10)); // radius, magnitude, ticks
ShakeHandler.trigger(entity, ShakeConfig.of(24.0F, 1.6F, 10));     // centred on an entity
```

## Config

```java
new ShakeConfig(
        24.0F,  // radius in blocks, 1 to 256
        1.6F,   // magnitude in degrees of camera swing at the epicentre, 0 to 20
        10,     // duration in ticks, how long it holds before fading
        8);     // fade in ticks, the tail after the hold
```

`of` uses a fade of 8 ticks.

Falloff is squared, so the shake stays local instead of rattling the whole render distance evenly. A player
at half the radius feels roughly a quarter of the magnitude.

## Picking a magnitude

Magnitude is in degrees, and it is genuinely small numbers. `1.6` reads as a solid impact. `5` is a
building collapsing. Past about `8` the camera stops reading as shaken and starts making the game hard to
play, so treat the `20` cap as a hard limit rather than a range to explore.

Overlapping shakes sum, and the total is capped so a repeating command block cannot make the view
unusable.

## Duration versus fade

The two spans are separate. Duration is the hold at full strength; fade is the decay after it. A short hold
with a long fade reads as an impact settling:

```java
new ShakeConfig(30.0F, 2.4F, 3, 20);
```

A long hold with a short fade reads as sustained rumbling that stops dead:

```java
new ShakeConfig(30.0F, 1.0F, 60, 4);
```
