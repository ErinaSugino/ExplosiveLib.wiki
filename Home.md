# Introduction
ExplosiveLib is a library mod for the game Vintage Story that adds alternative logic to define explosive blocks in a much more heavily customizable way than the existing vanilla counterpart. All added functionality is originally based on what the base game offers but sidesteps the vanilla logic entirely where possible to aim for maximum compaibility.

As library mod it only adds code and classes to the game which *can* be used by content mods to add content to the game but *does not do anything on its own*. This mod and wiki are solely intended for other modders aiming to create content with the added features of this library. None of this should matter to the end-user.

# The Rundown
This library adds:
* 1 new block class "BlockBombEX" needed as entry point to use the new features safely. It is solely a copy of the vanilla bomb block with changed class references to support custom block entity classes added by this library.
* 3 new block entity classes "BombEX", "BombFluid" and "BombCluster". These are, in detail:
    * BombEX - The base class, copy of vanilla BlockEntityBomb with added code to read a few more block attributes and call the correct custom explosion handlers. Opposite to the vanilla class fully "public" or "protected" (no private members) extensible.
    * BombFluid - A showcase extension to the base BombEX which loads block attributes to spawn liquids in the explosion crater. Inspired by the "Moat Bombs" mod.
    * BombCluster - A showcase extension to the base BombEX which loads block attributes to spawn multiple delayed explosions in a cluster bomb pattern.
* A new ShapeUtil generator that allows generating explosion ray vectors in a BlockFacing-specific conic shape culled by given spread accuracy.
* A new CreateExplosionDynamic handler in the IServerWorldAccessor domain (same as vanilla) to create custom explosions with the new options.
* **A HarmonyPatch** to the vanilla "BlockMaterialUtil.MaterialBlastDropChances" and "BlockMaterialUtil.MaterialBlastResistance" handlers, **changing their behavior**
    * This library allows support for custom explosion "blastTypes" that allow controlling drop chances. These vanilla functions called everywhere throughout the game and mods have been altered to support these potentially out-of-range values.

# Getting Started
For content mod creators just looking to add their own bomb blocks with custom behavior, check out [the new attributes](../Content-‐-Overview).

For code mod creates looking to add even more in-depth explosion behavior, check out [the new classes (not written)](#).