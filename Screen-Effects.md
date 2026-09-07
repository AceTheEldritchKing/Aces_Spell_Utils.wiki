# Screen Effects

Both of these are post-process passes on one player's screen. They take `ServerPlayer` or a
`Collection<ServerPlayer>`, so you choose exactly who is affected.

## Impact frame

Posterises the scene into two colours, split by scene luminance, then flickers by swapping which colour is
which before fading out. It is the freeze frame on a heavy hit.

```java
ImpactFrameHandler.trigger(serverPlayer, 0xFFFFFF, 0.55F, 10); // bright colour, intensity, ticks
```

The dark colour defaults to black. Name it yourself for a tinted flash:

```java
ImpactFrameHandler.trigger(serverPlayer, 0xFF3B3B, 0x1A0000, 0.55F, 10);
```

The full form exposes the flicker and the split point:

```java
ImpactFrameHandler.trigger(serverPlayer,
        0xFFFFFF,   // bright colour, what lands above the threshold
        0x000000,   // dark colour, what lands below it
        0.55F,      // intensity, 0 leaves the scene alone and 1 fully replaces it
        0.5F,       // threshold, luminance where the split happens
        10,         // duration in ticks
        2,          // flicker ticks, the length of each flicker phase
        0.0F);      // aberration strength, see below
```

Lower the threshold and more of the scene reads as bright. Raise it and only highlights survive.

`ImpactFrameHandler.DEFAULT_THRESHOLD` (0.5), `DEFAULT_FLICKER_TICKS` (3), and
`DEFAULT_ABERRATION_STRENGTH` (0) are public, so you can pass one and override its neighbour.

## Chromatic aberration

Splits the red and blue channels apart, strongest at the edges of the screen.

```java
ChromaticAberrationHandler.trigger(serverPlayer, 0.8F, 30); // strength 0 to 1, ticks
```

It also rides along with an impact frame when you pass a non-zero last argument, which keeps the two in
lockstep instead of running two independent timers:

```java
ImpactFrameHandler.trigger(serverPlayer, 0xFFFFFF, 0x000000, 0.55F, 0.5F, 10, 2, 0.6F);
```

Use the standalone call when the aberration should outlast the flash, and the add-on form when they are one
beat.
