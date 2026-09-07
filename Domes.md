# Domes

A dome is a coloured shell drawn in the world, plus a distortion pass behind it. It expands to full size,
holds there, and breathes in place until it expires. It reaches every player within 256 blocks.

```java
DomeHandler.trigger(level, pos, DomeConfig.of(0xFF2020, 8.0F, 200)); // colour, radius in blocks, ticks
```

Triggering a dome also fires a short [camera shake](05-Camera-Shake.md) at the same point, so the spawn lands
with weight. The kick stays brief no matter how long the shell lingers.

## The shape over time

```java
new DomeConfig(
        8.0F,                   // radius in blocks, 0.5 to 128
        200,                    // duration in ticks
        0.18F,                  // settleAt, the fraction of life spent expanding
        Easing.EASE_OUT_QUAD,   // how the radius grows during that fraction
        DomeShell.of(0xFF2020),
        DomePulse.of(),
        DomeWarp.of());
```

`settleAt` is the whole of the timing. At `0.18` the shell reaches full size in the first fifth of its life
and holds for the remaining four fifths. Push it to `1.0` and the dome grows for its entire duration, which
reads as a slow swell rather than a slam.

## Shell

How the surface itself looks. The visible band is a rim term, so the silhouette never moves; only the
falloff into it changes.

```java
new DomeShell(
        ColorRamp.of(0xFF2020),                     // sampled across the dome's life
        new Curve(0.0F, 1.0F, Easing.LINEAR),       // alpha, full at spawn fading to nothing at expiry
        2.25F,                                      // rimPower, 0.1 to 16
        0.25F);                                     // crownFade, 0 to 1
```

`rimPower` sets how thick the visible band is. Low values light most of the sphere; high values leave a thin
outline. `2.25` is the default and matches the reference material.

`crownFade` dims the top of the dome relative to its base. Zero lights the shell evenly.

Pass a multi-stop [ColorRamp](07-Shared-Values.md) to shift colour over the dome's life:

```java
DomeShell shell = new DomeShell(
        new ColorRamp(new int[]{0xFFDDAA, 0xFF2020, 0x330000}, Easing.LINEAR),
        new Curve(0.0F, 1.0F, Easing.EASE_OUT_QUAD), 2.25F, 0.25F);
```

## Pulse

The breathing once the shell has settled. It swings the rim exponent either side of its base, so the band
thins and thickens without the dome changing size.

```java
DomePulse.of();                 // 0.18 amount, 0.8 speed
new DomePulse(0.4F, 1.6F);      // amount 0 to 4, speed 0 to 8
DomePulse.none();               // a shell that holds perfectly still
```

The pulse is gated on settledness, so it eases in after the growth finishes instead of fighting it.

## Warp

A horizontal tear through the picture behind the dome, like a signal breaking up. Rows and time are both
quantised, so bands snap to a new offset rather than sliding.

```java
DomeWarp.of();                          // 0.012 strength, 120 rows, 0.35 density, 1.0 rate
new DomeWarp(0.02F, 60, 0.5F, 2.0F);
DomeWarp.none();                        // no distortion, just the shell
```

- `strength` - how far a torn row slides, as a fraction of screen width, up to `0.2`
- `rows` - scanlines the screen is cut into, where fewer rows means chunkier bands
- `density` - fraction of rows torn at once; a breaking signal leaves most of the picture intact
- `rate` - pattern redraws per tick, so the tear snaps to a new arrangement rather than crawling

The warp costs a full screen pass per dome, so only the nearest few draw it even when more are alive. The
shells themselves all still render.

## Turning parts off

Each layer is independent, which makes a plain barrier one line:

```java
new DomeConfig(6.0F, 100, 0.18F, Easing.EASE_OUT_QUAD,
        DomeShell.of(0x66E0FF), DomePulse.none(), DomeWarp.none());
```
