Here are definitions for some of the other terms used in this class library.

## Parquets

Outside the context of this library, a **parquet** (pronounced *pärˈkā*, i.e. "par-kay", in the United States) is a kind of flooring composed of wooden blocks arranged in a geometric pattern.

Within the context of this library, a **parquet** is the smallest interactive unit of the game word.  The world is, at the atomic level, composed of parquets and these are the units with which the player builds and that are available in the map editor.

Oftentimes in the context of other libraries or games the word "tile" is used to mean something similar; the word "parquet" is employed here to avoid ambiguity, underscoring that what is being discussed is a specific part of game logic, not a style of graphics.

Parquets are defined once and used many times throughout the game world's map.  Once a type of parquet is defined, each parquet of that type shares all the mechanical attributes of the definition.  For example, all silver coin collectibles award the player the same amount of money.

Some types of parquets, notably floors and blocks, may have statuses that are particular to a specific location; for example, the block at this location has been damaged, but that other one has not.

## Parquet-Related Terms

* **Parquet Stacks** hold parquets during game play.  Up to four parquets may simultaneously occupy a given location on the map, arranged as follows from top to bottom:

* Collectible
* Furnishings
* Blocks
* Floors

As an example, a Parquet Stack might consist of:

* a feather Collectible
* on a birdhouse Furnishing
* in a pine tree Block
* growing on a grass forest Floor.

Another example is:

* a rubber duck Collectible
* and no Furnishing
* on a water Block
* sitting in a dug out Stone Floor trench.

## Types of Parquets

* **Floor**s are a type of parquet.  They are the lowest layer of parquets, providing a background and context for other parquets and the various characters that inhabit the world.  Floors may be either filled in or dug out; if they are dug out they can contain liquid blocks.  Natural surfaces are implemented as floors.  Grass, sand, and ceramic tile are all examples of floors.

* **Block**s are a type of parquet.  They exist in a layer above floors and below furnishings.  Blocks are the most complex type of parquet, often the layer with which the player and other characters are interacting.  They may be gathered with the appropriate tools, broken down into collectibles, or crafted and placed in the world by the player.  They form walls, plants, and many other natural or artificial objects.  Blocks come in two flavors: solid or liquid; if liquid, they can only exist on the map on top of floors that are dug out.

* **Furnishing**s are a type of parquet.  They exist in a layer above blocks and below collectibles.  Furnishings are complex parquets that can have special behaviors.  Often they are crafted objects and may be placed or removed by the player.  Chests, doors, chairs, tables, light sources, and crafting stations are all examples of furnishings.

* **Collectible**s are a type of parquet.  Constituting the topmost layer, collectibles are simple parquets that represent items on the map that characters (such as the player) may pick up.  Often, they form as a result of breaking down blocks.  Collectible may be abstract entities such as health-granting hearts.  Flower petals, pinecones, silver coins, and copper ore are all also examples of collectibles.

## Inventory-Related Terms

* The player carries objects from the game world around with them in their **Inventory**.

* An **Item** is an any game object in the inventory.  Items never exist on the map, although they may be equivalent to parquets that exist on the map.

* In the right circumstances, the player may remove parquets from the map.  When a player does so, the parquets become items.  Furnishings and Blocks are said to be **Gather**ed from the map in this way, while Collectables are said to be **Collect**ed.  This distinction is important on the game design and implementation level but is invisible to the player.

## Map-Related Terms

* The **Map** is the entirety of the playable game world.

* **Map Region**s are sections of the game world in play.  Exactly one of these is in play at a time.  Map Regions are composed of stacks of parquets.  All of a given Map Region's parquets exists on the same elevation level, although regions may be higher or lower than one another.  Exits from the current region to other regions may be defined at any specific location.

* **Map Chunk Grid**s are sections of the game world equivalent to Map Regions, but in an uninitialized state before play begins.  They consist of Map Chunks together with locations that have been designated as exits or spawn points.  Map Regions may be generated from Map Chunk Grids in a procedural process at the time of load.

* **Map Chunk**s are small subsections of the Map.  They come in two flavors.  Custom map chunks are "Handmade" segments of parquets which will be loaded exactly as they are laid out in the editor.  Procedural map chunks consist of instructions describing the parquets to procedurally generate in this location on the grid.
