# Definitions

First, let us define the word that makes the name of the library.

## Parquets

Outside the context of this library, a **parquet** (pronounced *pärˈkā*, i.e. "par-kay", in the United States) is a kind of flooring composed of wooden blocks arranged in a geometric pattern.

Within the context of this library, a **parquet** is the smallest interactive unit of the game word.  The world is, at the atomic level, composed of parquets and these are the units with which the player builds and that are available in the map editor.

Oftentimes in the context of other libraries or games the word "tile" is used to mean something similar; the word "parquet" is employed here to avoid ambiguity, underscoring that what is being discussed is a specific part of game logic, not a style of graphics.

Parquets exist in stacks.  At any given location on the map, there may be up to four parquets simultaneously, arranged in the following order from top to bottom:

* Collectables
* Furnishings
* Blocks
* Floors

Parquets are defined once and used many times throughout the game world's map.  Once a type of parquet is defined, each parquet of that type shares all the mechanical attributes of the definition.  For example, all silver coin collectables award the player the same amount of money.

Some types of parquets, notably floors and blocks, may have statuses that are particular to a specific location; for example, the block at this location has been damaged, but that other one has not.

## Types of Parquets

* **Floor**s are a type of parquet.  They are the lowest layer of parquets, providing a background and context for other parquets and the various characters that inhabit the world.  Floors may be either filled in or dug out; if they are dug out they can contain liquid Blocks.  Natural surfaces are implemented as floors.  Grass, sand, and ceramic tile are all examples of floors.

* **Blocks**s are a type of parquet.  They are exist in a layer above floors and below furnishings.  Blocks are the most complex type of parquet, often the layer with which the player and other characters are interacting.  They may be gathered with the appropriate tools, broken down into collectables, or crafted and placed in the world by the player.  They form walls, plants, and many other natural or artificial objects.  Blocks come in two flavors: solid or liquid; if liquid, they can only exist on the map on top of floors that are dug out.

* **Furnishing**s are a type of parquet.  They exist in a layer above blocks and below collectables.  Furnishings are complex parquets that can have special behaviors.  Often they are crafted objects and may be placed or removed by the player.  Chests, doors, chairs, tables, light sources, and crafting stations are all examples of furnishings.

* **Collectable**s are a type of parquet.  They are the topmost layer of parquets.  Collectables are simple parquets that represent items on the map that characters such as the player may pick up.  Often, they form as a result of breaking down a block.  Collectables may also be abstract entities such as hearts that grant health.  Flower petals, pinecones, silver coins, and copper ore are all examples of collectables.

## Other Terms

Here are definitions for some of the other terms used in this class library.

* The **Map** is the entirety of the playable game world.

* **MapRegion**s are sections of the game world in play.  One of these is playable at a time.  All of a given Map Region's parquets exists on the same elevation level, although regions may be higher or lower than one another.  Exits from the current region to other regions may be defined at any specific location.

* **MapChunkGrid**s are sections of the game world before play begins.  They consist of Map Chunks together with points that have been designated as exits or spawn locations.  Map Regions may be generated from MapChunkGrids in a procedural process at the time of load.

* **MapChunk**s are subsections of a Map Chunk Grid.  They come in two flavors: they may either be instructions indicating the type of terrain to generate procedurally, or they me be hand-edited segments to be loaded as they are.
