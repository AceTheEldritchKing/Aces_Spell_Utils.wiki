# Shared Values

Three small types show up across the ribbon, roar, and dome configs. They live in
`net.acetheeldritchking.aces_spell_utils.ribbon` because ribbons used them first.

## Easing

```java
Easing.LINEAR
Easing.EASE_IN_QUAD
Easing.EASE_OUT_QUAD
Easing.EASE_IN_OUT_QUAD
Easing.EASE_IN_CUBIC
Easing.EASE_OUT_CUBIC
```

`EASE_OUT_QUAD` is the usual choice for anything expanding, since it covers most of the distance early and
settles rather than arriving at full speed.

These ordinals cross the network. If you add easings later, put them on the end and never reorder the
existing ones, or old clients will read the wrong curve.

## ColorRamp

Interpolates between up to 8 colour stops.

```java
ColorRamp.of(0xFF2020);                                            // one solid colour
new ColorRamp(new int[]{0xFFDDAA, 0xFF2020, 0x330000}, Easing.LINEAR);
```

`at(t)` samples it, with `t` from 0 to 1. What that span means depends on the effect: over a dome's life
from spawn to expiry, or along a ribbon from its oldest end to the entity.

## Curve

A value that changes across the same 0 to 1 span, with an easing between the two ends.

```java
Curve.of(0.18F);                                // 0.18 at the head, 0 at the tail
new Curve(0.18F, 0.05F, Easing.EASE_OUT_QUAD);  // head, tail, easing
```

`head` is the value at `t = 1` and `tail` the value at `t = 0`. For a ribbon the head is the entity end, so
`Curve.of(width)` gives a strip that is widest at the entity and tapers to nothing behind it.

For a dome the span is time instead of distance, so `new Curve(0.0F, 1.0F, ...)` starts at full alpha and
fades to nothing by the end of the dome's life.

## Clamping

Every config record clamps its fields in its constructor and substitutes a default for null. Out of range
values are corrected rather than throwing, and a non-finite float falls back to the default rather than
propagating a NaN into the renderer.

```java
new DomePulse(99.0F, -1.0F); // becomes 4.0F and 0.0F
```

This means you can build a config from user input, a datapack, or a config file without validating it
first.
