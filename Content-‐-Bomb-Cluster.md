# Overview
A soft extension to the base "BombEX" class. It offers utility to spawn multiple delayed explosions from the same source (like a scatter bomb exploding into multiple smaller bombs). In order to do this and as a low-level showcase this does not support dynamic explosions as the level of complexity would have been to big for this niche proof-of-concept. Therefor only vanilla sphere explosions with vanilla attributes are supported.

# Reference
*None*

# Content

<details><summary><h2>blastRadius</h2></summary>
Ye old faithful vanilla blastRadius, determines how big the maximum destructive power in blocks is for the main explosion. Defaults to 6.
</details>

<details><summary><h2>injureRadius</h2></summary>
Ye old faithful vanilla blastRadius, determines how big the maximum entity damaging power in blocks is for the main explosion. Defaults to 8.
</details>

<details><summary><h2>scatterRadius</h2></summary>
The blastRadius for each secondary explosion. Defaults to 3. Maximum is 16. Can be 0 to have non-destructive cluster explosions even if the main explosion destroys blocks.
</details>

<details><summary><h2>scatterInjureRadius</h2></summary>
The injureRadius for each secondary explosion. Defaults to 4.
</details>

<details><summary><h2>scatterDistance</h2></summary>
The distance in blocks from the actual bomb in which secondary explosions randomly spawn. They will always be on the same Y-level as the main bomb. Defaults to 8.
</details>

<details><summary><h2>scatterCount</h2></summary>
The amount of secondary explosions randomly occurring as per above stats and random delays. Defaults to 5.
</details>