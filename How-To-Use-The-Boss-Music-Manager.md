# How To Use The Boss Music Manager
A simple how-to for understanding how the Boss Music Manager works!

## What Is it?
The Boss Music Manager (BMM) class is a general music manager class specifically for the GenericBossEntity and UniqueBossEntity class (the variant is called Unique Boss Music Manager). The BMM class has the option for playing a default boss theme, a transition theme, an alt theme, or not using the manager at all!

There are methods in the GenericBossEntity and UniqueBossEntity class which you can override; these affect the BMM class and what music plays.

## Boss Entity Methods

### `public boolean hasCustomMusic()`
A Boolean method, return `true` to utilize the BMM class or return `false` if you wish to create your own music manager.

### `public SoundEvent getBossMusic()`
A SoundEvent method, return a SoundEvent that you want to use for the general boss theme.

### `public SoundEvent getTransitionMusic()`
A SoundEvent method, return a SoundEvent that you want to use for the transition boss theme.

### `public SoundEvent getOtherPhaseMusic()`
A SoundEvent method, return a SoundEvent that you want to use for the alternatice boss theme.

### `public boolean changeMusicOnPhaseChange()`
A Boolean method, return `true` if you want music to change depending on phases changes for your boss. Set to `false` if you don't want the music to change for the entire fight.

### `public int usePhaseForMusicChange()`
A int method; this takes in an integer value corresponding to the Phase Enum value for when you want the music to change. This takes in a value between 1-11, 1 corresponding to the SecondPhase and so on, with 11 denoting the TwelfthPhase value.

### `public boolean hasTransitionPhase()`
A Boolean method, return `true` if you have a transition phase for your boss. Set this to `false` if your boss does not have a transition phase.

### `public int usePhaseForMusicChange()`
A int method; this takes in an integer value corresponding to the Phase Enum value for when you want the transition music to play. This takes in a value between 1-11, 1 corresponding to the SecondPhase and so on, with 11 denoting the TwelfthPhase value.