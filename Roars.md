# Roars

A roar distorts the screen around a point in the world. It reaches every player within 128 blocks, and each
of them sees it centred wherever that point lands on their own screen.

There are two styles. They share one config record but use different fields, so build them with the
matching factory rather than the constructor.

## Zoom

The picture streaks outward from the source. This is the effect on its own, with nothing sweeping.

```java
RoarHandler.trigger(entity, RoarConfig.of(0.9F, 30)); // strength, ticks
```

`of` is shorthand for the zoom style on an ease-out curve. The full factory adds the falloff:

```java
RoarConfig.zoom(
        0.9F,                   // strength, how far the streak reaches, 0 to 1
        0.6F,                   // sharpness, 0 streaks the whole screen evenly and 8 keeps it to the edges
        30,                     // duration in ticks
        Easing.EASE_OUT_QUAD);  // how the strength decays over that duration
```

Low sharpness reads as speed. High sharpness leaves the middle of the screen readable, which matters when
the player still has to fight whatever is roaring.

## Ring

A band of blur and refraction sweeps outward, leaving the rest of the screen untouched.

```java
RoarConfig.ring(
        1.2F,                   // radius the band travels to, in aspect corrected UV
        0.18F,                  // thickness of the band, 0.01 to 1
        0.3F,                   // blur inside the band, 0 to 0.5
        0.12F,                  // refraction inside the band, 0 to 0.5
        30,                     // duration in ticks
        Easing.EASE_OUT_QUAD);  // how the radius grows over that duration
```

Radius and thickness are in aspect corrected UV, where the centre of the screen to the top edge is `0.5`. A
radius of `1.2` therefore carries the band well off the screen before the effect ends, which is what makes
it read as passing the viewer.

Blur softens what is inside the band; refraction bends it sideways. Both at once reads as a pressure wave,
blur alone as a heat haze.

## Choosing the centre

```java
// follows the entity, so the centre tracks it if it moves mid-roar
RoarHandler.trigger(entity, config);

// pinned to a spot, for a roar with no creature behind it
RoarHandler.trigger(level, pos, config);

// an explicit audience, when the default 128 block range is not what you want
RoarHandler.trigger(players, entity, config);
```

A viewer standing inside the source, or with the source behind them, is skipped rather than shown a
mirrored centre.
