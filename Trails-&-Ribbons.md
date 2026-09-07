# Trails and Ribbons

Both attach to a moving entity and follow it until you detach them or it dies. Neither has a duration,
because a projectile's flight time is not known when you fire it.

They reach every player already tracking the entity, including players who start tracking it later.

## Trails

Particles spaced along the path the entity actually moved, rather than one per tick at its current
position. Fast projectiles stay continuous instead of dotted.

```java
TrailHandler.attach(projectile, TrailConfig.of(TrailParticleOptions.of(0x39FF6A, 1.0F), 3));
TrailHandler.detach(projectile);
TrailHandler.isAttached(projectile);
```

```java
new TrailConfig(
        TrailParticleOptions.of(0x39FF6A, 1.0F),  // colour and scale
        3,      // density, particles spaced along each tick of movement, 1 to 16
        1.0F,   // yOffset in blocks, to lift the trail off the entity's feet
        0.05F,  // spread in blocks, random scatter around the path
        0.0F);  // speed, initial outward drift
```

Any vanilla `ParticleOptions` works too. `TrailParticleOptions` is provided because it takes a colour and a
scale directly, which vanilla's particles mostly do not.

## Ribbons

A mesh strip through the entity's recent positions, tapering from the entity end to the oldest end. Use it
for sword arcs and beam tails, where a particle trail would read as too grainy.

```java
RibbonHandler.attach(entity, RibbonConfig.of(0x66E0FF, 0.18F, 20)); // colour, width, length
RibbonHandler.detach(entity);
RibbonHandler.isAttached(entity);
```

```java
new RibbonConfig(
        new ColorRamp(new int[]{0x2E1A66, 0x66E0FF, 0xFFFFFF}, Easing.LINEAR),
        new Curve(0.18F, 0.0F, Easing.EASE_OUT_QUAD),  // width in blocks, entity end to oldest end
        Curve.of(1.0F),                                // alpha, same direction
        20,                                            // length in tick samples, 2 to 128
        false);                                        // additive blending
```

`length` counts tick samples, so it sets how long the ribbon lingers rather than how long it is in blocks.
A fast entity with a short length still draws a long strip.

Width is clamped to 4 blocks per end. Set `additive` for something glowing; leave it off for a solid
material like a blade.

See [Shared Values](07-Shared-Values.md) for how `ColorRamp` and `Curve` sample from the entity end to the tail.

## Cleaning up

Detaching is optional. A trail or ribbon on an entity that dies is swept automatically, so a projectile
that expires on impact needs no bookkeeping. Call `detach` when the entity survives and the effect should
stop, such as a dash ending on a player.
