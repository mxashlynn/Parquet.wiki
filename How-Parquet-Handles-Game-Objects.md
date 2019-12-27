The vast majority of game objects in a given Parquet game consist of details set at design time that do not change at any point during play.  Parquet tracks these as "Entities".

This is _not_ an Entity-Component System.

Rather, it is a means of transforming database-like game object definitions into a series of immutable classes that are initialized at game start and referenced over and over again during play.

Here is how the system works.

## Entities
An **Entity** could be considered the fundamental concept in the Parquet library.  It models the parts of a game object that do not change from one instance to another.

## EntityIDs and EntityCollections

As part of their definition, every Entity has an ID, providing a means to track and rapidly swap large numbers of Entities.

Many different game objects can then share a single definition when working out their game rules and behaviors.  For example, we might define what it means to be a bunny and then introduce many bunnies around the place; they would all share our original definition.  In this sense, you could think of Entities as equivalent to C# classes.

As the analogy with C# classes would suggest, Parquet also provides a means to track individual instances of each Entity -- a way to have a collection of five individual bunnies, rather than simply the idea of a bunny.

These individuals are similar to C# object instances, and Parquet represents them as **EntityID**s.

Individual game objects are represented and referenced as instances of EntityIDs within **EntityCollection**s.  An EntityCollection can contain any number of Entities of the same general sort -- bunnies with other critters, wooden planks with other types of flooring, and so on.

## All: Where Entities Are Defined

An EntityID is used to look up the singular Entity definition from the appropriate EntityCollection.  Most of the time, this is done via one of the canonical Entity collections provided by the "**All**" super-collection.  This allows (hopefully!) fluent constructions in code such as

`block1 = All.Parquets.Get<Block>(1)`

where 1 is the ID.

Using lines of code like this, the library looks up the game object definitions for any particular game object as needed when game rules are checked or game elements interact.

All is populated during initialization and remains immutable afterward, serving as the source of truth about the parts of game objects that do not change during play.

## Entity Status

Of course, even in a Parquet game many game objects have details that _do_ change over time.

For example, one of the bunnies might hop over from the clover down to the brook, and the game would need to track where exactly that specific bunny had moved.

If individual game objects must have mutable state like this, then a separate partner class captures those details.  Such classes always end in the word "Status"; examples include **ParquetStatus** for floors and blocks, or **BeingStatus** for player characters and NPCs.

## Entity Types and Sub-Types

Most of the time when we are talking about a group of Entities we are talking about a group of similar Entities, such as those bunnies.

Many of the game objects that Parquet deals with can be grouped together like this into collections with shared characteristics.  In such a collection, Parquet guarantees that all the given Entities have the same general type of information in their definition.

The types of Entities that Parquet knows about are:
- Beings
    - Player Characters
    - NPCs
    - Critters
- Parquets
    - Floors
    - Blocks
    - Furnishings
    - Collectibles
- Recipes
    - Crafting Recipes
    - Room Recipes
- Quests
- Biomes
- Items

Similar to how a C# compiler provides type-checking for C# objects, Parquet defines valid ID ranges for all Entity types and sub-types.

## Tags: Grouping Entities Across Types

Sometimes we want to talk about Entities that are not in the same formal group but nevertheless share a characteristic.  For example, we might be interested to note that one of the bunnies is bright pink, and that there are similar pink flowers down by the brook.

For scenarios like this, Parquet provides a way to identify characteristics outside the scope of the formal definition.  Narrative, aesthetic, or mechanical features can be tagged to indicate what informal attributes they exhibit.

This allows for the definition of Entities that rely on a loose category of other Entities.  For example, a volcanic Biome might be interested in every parquet that has the "Volcanic" tag, or a candy Crafting Recipe might be interested in any Item with the "Sugary" tag.

To support this kind of flexibility, more than one **EntityTag** can coexist on a specific Entity.

## More Details

For more technical details, please read the remarks on the [Entity](https://github.com/mxashlynn/Parquet/blob/master/ParquetClassLibrary/Entity.cs) class and related classes.