# Testing In Game

Two ways to see the effects without writing code: the example items, and the `/roar` command.

## Example items

Every VFX system ships an example item in the mod's creative tab. Right click to fire.

| Item | Effect |
|---|---|
| `example_impact_frame_white` | impact frame, and the same in red, blue, green, purple |
| `example_impact_frame_white_aberration` | impact frame with the aberration add-on |
| `example_chromatic_aberration` | chromatic aberration on its own |
| `example_roar` | zoom style roar |
| `example_roar_ring` | ring style roar |
| `example_dome` | a dome placed 12 blocks ahead of you |
| `example_trail` | toggles a particle trail on yourself |
| `example_ribbon` | toggles a ribbon on yourself |

The trail and ribbon items toggle, so right click again to remove them.

The dome item deliberately places its dome ahead of you rather than on you. A dome centred on the camera
has no silhouette left to draw, so you would be standing inside a wash of colour instead of seeing the
shell.

These are demo items, not content. They sit in `ExampleItemRegistry` alongside your existing examples, so
remove those entries if you would rather they not ship.

## The /roar command

Permission level 2, which is what a command block runs at. Every branch accepts `~ ~ ~` for the block's own
position.

```
/roar zoom at ~ ~ ~
/roar ring at ~ ~ ~
/roar dome at ~ ~ ~
/roar shake at ~ ~ ~
```

With arguments:

```
/roar zoom  at ~ ~ ~ <strength 0-1> <sharpness 0-8> <duration>
/roar ring  at ~ ~ ~ <radius 0-2> <thickness 0.01-1> <blur 0-0.5> <refraction 0-0.5> <duration>
/roar dome  at ~ ~ ~ <radius 0.5-128> <duration>
/roar shake at ~ ~ ~ <radius 1-256> <magnitude 0-20> <duration>
```

Dome defaults are radius 8 and 200 ticks. A good first test:

```
/roar dome at ~ ~ ~ 8 200
```

Stand a few blocks back from the command block. A radius of 8 centred on it will swallow you, and the rim
washes out from inside.

The zoom and ring branches also take an entity selector instead of `at`, which pins the roar to whatever
it matches:

```
/roar zoom @e[type=minecraft:ravager,limit=1]
```

Use `execute at` to retarget any branch from somewhere else:

```
/execute at @p run roar dome at ~ ~5 ~ 12 300
```
