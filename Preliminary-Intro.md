# Getting Started

## Where the calls go

Every effect is triggered from **server side code**. The handlers ignore a client level on purpose, so a
call from the wrong side does nothing rather than desyncing.

```java
if (!level.isClientSide()) {
    RoarHandler.trigger(player, RoarConfig.of(0.9F, 30));
}
```

Inside a spell, an item's `use`, or an entity's tick, that guard is usually already there.

## Who sees the effect

Two groups, depending on the system:

```java
// screen effects target players you name
ImpactFrameHandler.trigger(serverPlayer, 0xFFFFFF, 0.55F, 10);

// world effects reach everyone near the point, so pass a level and a position
DomeHandler.trigger(level, pos, DomeConfig.of(0xFF2020, 8.0F, 200));  // 256 block range
RoarHandler.trigger(level, pos, RoarConfig.of(0.9F, 30));             // 128 block range

// entity effects reach everyone already tracking that entity
RibbonHandler.attach(projectile, RibbonConfig.of(0x66E0FF, 0.18F, 20));
```

## Durations

Every duration is in **ticks**, 20 to the second, and every one is clamped to a minute at most. Config
records clamp their own fields in the constructor, so an out of range value is corrected rather than
throwing.

```java
DomeConfig.of(0xFF2020, 999.0F, 5);  // radius clamps to 128, duration stays 5
```

## Colours

Colours are packed `0xRRGGBB` ints. There is no alpha channel in them; opacity is its own field wherever an
effect has one.

## Where to go next

- [Screen Effects](https://github.com/AceTheEldritchKing/Aces_Spell_Utils/wiki/Screen-Effects) for the simplest calls
- [Roars](https://github.com/AceTheEldritchKing/Aces_Spell_Utils/wiki/Roars) and [Domes](https://github.com/AceTheEldritchKing/Aces_Spell_Utils/wiki/Domes) for the bigger set pieces
- [Testing In Game](https://github.com/AceTheEldritchKing/Aces_Spell_Utils/wiki/Testing-In-Game) to try everything without writing code first
