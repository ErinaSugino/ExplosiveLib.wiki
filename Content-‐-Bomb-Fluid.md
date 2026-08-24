# Overview
An extension to base "BombEX" class. Does everything it does but also allows you to define a fluid that gets spawned in the crater. Liquid spawning, inspired by the "Moat Bombs" mod, only happens below world sea level as to not flood the air.

# Reference
Has and requires all attributes of [BombEX](Content-‐-BombEX).

# Content

<details><summary><h2>spawnLiquid</h2></summary>
The block code of the liquid to spawn. If you want to just spawn water sources for moat creation that would be "base:water-still-7". Which is also the default value. Meaning if you create a bomb block that uses "BlockBombEX" and "BombFluid" as block and block entity classes respectively whose bomb-related attributes are nothing more than `"explosions": []` you get a perfectly normal vanilla stone bomb that fills the crater with water!
</details>

<details><summary><h2>canReplace</h2></summary>
A wildcard-supporting block code for another liquid that may get replaced. If, for example, you want to make a water-placing bomb that also turns flowing water into sources, that would be "water-*". Which is also the default!
</details>