# Detecting Rooms

## Definitions

*Coordinates* are given in (x, y).

A *ParquetStack* is a collection of parquets containing at most one of each type of parquet:
1. a Floor;
2. a Block;
3. a Furnishing;
4. a Collectible.

An *Enclosing Furnishing* is a Furnishing marked as Enclosing at design time. (E.g., doors are Enclosing.)

An *Entry Furnishing* is a Furnishing marked as an Entry at design time. (E.g., stairs and doors are Entry.)

A *Liquid Block* is a Block marked as Liquid at design time. (E.g., water blocks are Liquid.)

A *Space* is a ParquetStack together with its Coordinates.

A *Walkable Space* is a Space such that:
1) It has a non-null, non-empty Floor; _and_
2) It does not have a Block; _and_
3) it does not have an Enclosing Furnishing.

An *Enclosing Space* is a Space such that:
1) It has a non-Liquid Block; _or_
2) It has an Enclosing Furnishing.

An *Obstructed Space* is any space that is neither a Walkable Space nor an Enclosing Space.
These include Spaces without floors and Spaces with Liquid Blocks.

An *Entry Space* is a Walkable Space or an Enclosing Space that contains an Entry Furnishing.

A *Potential Walkable Area* is a collection of 4-connected Walkable Spaces.

A *Valid Walkable Area* is a Potential Walkable Area such that:
1) there are at least the minimum number of Walkable Spaces; _and_
2) there are no more than the maximum number of Walkable Spaces; _and_
3) given an arbitrary Walkable Space within the PWA it is possible to reach every other Walkable Space in the PWA using only 4-connected movements to only other Walkable Spaces.  (That is, without ever "stepping on" a non-Walkable Space.)

A *Potential Perimeter* is a collection of 4-connected Enclosing Spaces.

A *Valid Perimeter* is a Potential Perimeter such that:
1) given an arbitrary Enclosing Space within the PP it is possible to reach every other Enclosing Space in the PP using only 4-connected movements to only other Enclosing Spaces.  (That is, without ever "stepping on" a non-Enclosing Space.)

_Note_ that both Valid Walkable Areas and Valid Perimeters have the following property:
From any given Space, it is possible to reach every other Space in the collection through 4-connected movements.

_Note_ further that this means Perimeters may contain spurs intruding into the enclosed Walkable spaces or extruding outward into the surrounding area.

_Note_ also that Perimeters and Walkable Areas may surround Obstructing Spaces but may not contain them.

A *Potential Room* is:
1) a Valid Walkable Area;
2) a Valid Perimeter;

A *Valid Room* is a Potential Room such that:
1) every space in its Valid Walkable Area is surrounded by it's Valid Perimeter; _and_
2) Together, its Valid Walkable Area and its Valid Perimeter contain at least one Entry Space.

Valid Rooms also track their location via the Coordinates of their upper-leftmost Space.
Valid Rooms also track their assigned Type.

A Space is said to be *Just Outside* a Potential Walkable Area iff:
1) it is not in the PWA; _and_
2) its Coordinates differ from those of a Space in the PWA by exactly +/- 1 in either X or Y but not both/

## Algorithm

### Once a Region Finishes Loading

1) Find all Potential Walkable Areas
    a) Scan an entire Region row-by-row by examining each ParquetStack in a given row.
    b) At each Space _s_ for which _s_ is a Walkable Space, examines the two neighbors of _s_ which have already been encountered. (These are the Space to the left of _s_ and the Space above _s_ .)
        i)  If both neighbors are non-Walkable Spaces, create a new list of Walkable Spaces and add _s_;
        ii) If only one neighbor is a Walkable Space, add _s_ to the list of spaces that contains that neighbor;
        iii) If both neighbors are Walkable Spaces, merge their lists and add _s_ to it.
    c) We now have all the Potential Walkable Areas.
2) Find all Potential Rooms
    a) For each Potential Walkable Area, find all of the Spaces that are Just Outside the area.
        i) For each Space in the Just Outside list, if it is an Enclosing Space add it to a Potential Perimeter.
        ii) Pair this Potential Perimeter with the Potential Walkable Area from step 1 and add the pair to a collection of Potential Rooms.
    b) We now have all Potential Rooms.
3) Validate Perimeters
    a) For each Potential Perimeter, begin at an arbitrary Space and perform a 4-connected Depth-First Search.
    b) If the search returns every other Space in the PP, the PP is a Valid Perimeter.
    c) Discard all Potential Rooms that do not have Valid Perimeters.
4) Validate Walkable Areas.
    a) If there are more Spaces in the Potential Room's PWA than the maximum, discard the area.
    b) If there are fewer Spaces in the Potential Room's PWA than the minimum, discard the area.
    c) Begin at an arbitrary Walkable Space within the VWA and perform a 4-connected Depth-First Search.
    d) If the search does not return every other Space in the VWA, discard the Potential Room.
5) Validate Rooms.
    a) For each Potential Room:
        i) For each Space in the VWA, ensure that there is a Space in the VP in each of the 4-connected directions, at some distance.  (*HOW DO WE DO THIS EFFICIENTLY?*)  If not, discard this Potential Room.
        ii) If the VWA does not contain at least one Entry Space _and_ the VP does not contain at least one Entry Space, discard this Potential Rom.
    b) We now have all Valid Rooms.
6) Determine Room Types
    a) For each Valid Room:
        i) Compare WPA and PP Space counts, and WPA and PP Space contents against the list of Room Recipes.
        ii) Sort matching Room Recipe by their priority.  The highest priority match is the Type of this Valid Room.

### During Play

1) Once a Space's ParquetStack is Altered:
    a) Repeat the above algorithm, but instead of over the entire Region, over the square subregion surrounding the altered Space whose dimensions are the maximum number of Walkable Spaces in a VWA.
