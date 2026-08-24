# Overview
The "BombEX" Block Entity class is the basis for all things added by ExplosiveLib. In its core it is a copy of the vanilla "BlockEntityBomb" class just with changed calls and references. Important for you, however, are only the additional attributes that this block entity recognizes and what you can do with them.

# Reference
For dynamic explosions as those added by most block entities of ExplosiveLib, there isn't "an explosion" to define anymore. There is "a list of individual explosion configurations". These all happen on the same tick and contribute to the resulting "one explosion" but allow defining mixed-pattern behavior. The following defines all values that belong to a single configured explosion and which values, if you do not set them yourself, are given.

```json
{
    "blastRadius": "Block radius of maximum block destruction, like in vanilla. [Min: 1, Max: 16, Default 4]",
    "injureRadius": "Block radius in which entites get damages, like in vanilla. [Min: 1, Max: 24, Default: 8]",
    "spreadRadius": "Precision of directional explosion. 1 = full 180°. 0 = laser precision. Only affects ringType = 1. [Min: 0, Max: 1, Default: 0.5]",
    "falloff": "Factor of air resistance effectiveness. [Min: 0.1, Max: 2, Default: 1]",
    "piercing": "Factor of block resistance bypass. [Min: 1, Max: 10, Default: 1]",
    "ringType": "Explosion shape; 0 = vanilla sphere, 1 = directional cone. [Default: 0]"
}
```

The direction of the cone shape explosion is determined by placement direction of the bomb block - meaning you need to add the HorizontalRotatable behavior to make it go places.

# Content

<details><summary><h2>fuseTime</h2></summary>
The time in seconds the bomb takes between lighting the fuse and exploding - now configurable! Defaults to the vanilla 0.75
</details>

<details><summary><h2>fuseSound</h2></summary>
The SFX file being played as lit fuse sound - now configurable! Defaults to the vanilla "base:sounds/effects/fuse".
</details>

<details><summary><h2>fusePos</h2></summary>
The XYZ coordinates as array of the position of the spark VFX for the lit fuse - now configurable! For when your bomb has a non-centered shape or non-vanilla height. Defaults to the vanilla [0.45,0.3,0.45].
</details>

<details><summary><h2>blastType</h2></summary>
The vanilla blastType enum being 0 = Ore, 1 = Stone and 2 = Scrap bomb.<br>
However unlike vanilla, this now supports more values; if you want your bomb to only drop 25% of the normal amount use 10 and 11 respectively for Ore and Stone. Want no drops at all? 20 and 21 got you covered.
</details>

<details><summary><h2>explosions</h2></summary>
An array of explosion configs as per structure above. If this isn't given, your bomb ain't exploding. This is what replaces the vanilla top-level "blastRadius" and "injureRadius".<br>
<br>
Minimum viable example for a completely vanilla stone bomb explosion would be:

```json
[]
```

Yep. Just empty. The default values are vanilla. However, this empty array **is required**.
</details>