# LabyrinthDef
## Template:
`
   <PRimUtility.LabyrinthDef>

	<defName>string</defName>
	<label>string</label>
        <isFilled>bool</isFilled>
        <isWalled>bool</isWalled>
        <isOutlined>bool</isOutlined>
        <isRoofed>bool</isRoofed>
        <isShellRoofed>bool</isShellRoofed>
        <isShellFloored>bool</isShellFloored>
        <isCaveLike>bool</isCaveLike>
        <isInZDir>bool</isInZDir>
        <isInPosDir>bool</isInPosDir>
        <isOutZDir>bool</isOutZDir>
        <isOutPosDir>bool</isOutPosDir>
        <isWalkIn>bool</isWalkIn>
        <isWalkOut>bool</isWalkOut>
        <isOutDoored>bool</isOutDoored>
        <UseBlockFloors>bool</UseBlockFloors>
        <SpaceCorner>(int,0,int)</SpaceCorner>		
        <SpaceVector>(int,0,int)</SpaceVector>		
        <PathWidth>int</PathWidth>
        <BlockDefName>string</BlockDefName>
        <FloorDefName>string</FloorDefName>
        <DoorDefName>string</DoorDefName>
        <BlockStuffDefName>string</BlockStuffDefName>
        <FloorBlockDefName>string</FloorBlockDefName>
        <DoorStuffDefName>string</DoorStuffDefName>
        <encounterDefNames>
			<li>string</li>
			<li>string</li>
	</encounterDefNames>
        <lootDefNames>
			<li>string</li>
	</lootDefNames>
        <MapSize>(int,1,int)</MapSize>
        <WorldObjName>string</WorldObjName>
	<IsLinked>bool</IsLinked>
	<LinkedLabyrinthDefNames>
	               <li>string</li>
	</LinkedLabyrinthDefNames>
	<TargetBiome>string</TargetBiome>
        <StepsAway>int</StepsAway>
  </PRimUtility.LabyrinthDef>
`

## Functionality
The LabyrinthDef configures individual instances of labyrinths being generated inside of RimWorld. LabyrinthDefs are used by other defs to identify labyrinths to be generated. 
### Basics
`<PRimUtility.LabyrinthDef>`

With PrimUtility implemented, use the namespace _PRimUtility_ to call to LabyrinthDef inside of any the RimWorld Defs designations.    


`<defName>string</defName>`

Same as other defs, the defName is the unique identifier string that is used to find this instance of the def. 


`<label>string</label>`

Same as other defs. Not particularly needed in game.

### Production
`<isFilled>bool</isFilled>`

If the area of the labyrinth outside of the path is filled in with the `<BlockDefName>` or the `<FloorBlockDefName>` depending on `<UseBlockFloors>`


`<isWalled>bool</isWalled>`

If `<isFilled>` is false, then if the path area will be contoured with the `<BlockDefName>` or the `<FloorBlockDefName>` depending on `<UseBlockFloors>`


`<isOutlined>bool</isOutlined>`

If `<isFilled>` is false, then if the outside border of the labyrinth will be contoured with the `<BlockDefName>` or the `<FloorBlockDefName>` depending on `<UseBlockFloors>`


`<isRoofed>bool</isRoofed>`

If the path area has roofing over it.


`<isShellRoofed>bool</isShellRoofed>`

If `<isFilled>` is false, then if the area outside of the path has roofing over it.


`<isShellFloored>bool</isShellFloored>`

If `<isFilled>` is false, then if the area outside of the path has terrain of `<FloorDefName>`. (The path always has terrain of `<FloorDefName>`)


`<isCaveLike>bool</isCaveLike>`

If the labyrinth uses randomization and displacement based pathfinding. Makes path more organic and allows for diagonal path connections. `<CaveLike>` severely limits encounter room size, and may result in path breaching. 


`<isOutDoored>bool</isOutDoored>`

If the entrances and exits where the path meets the outline are filled with `<DoorStuffDefName>`.


`<UseBlockFloors>bool</UseBlockFloors>`

If the outer path areas, as defined by `<isFilled>,<isWalled>, and <isOutlined>` are filled using <FloorBlockDefName>


### Enterance and Exit
`<isInZDir>bool</isInZDir>`

`<isInPosDir>bool</isInPosDir>`

`<isOutZDir>bool</isOutZDir>`

`<isOutPosDir>bool</isOutPosDir>`

`<isWalkIn>bool</isWalkIn>`

`<isWalkOut>bool</isWalkOut>`

Okay these don't really represent my best work and may be overhauled soon... The idea is to create entrances and "exits" along the edges of the labyrinth. `<isWalkIn>` and `<isWalkOut>` indicate if the labyrinth has an exit or entrance to walk into or out of. I suggest using walk in but not walk out as much due to the encounter system. Teleporters can also be used to bring pawns into or out of the labyrinth. 
`<isInZDir>` and '<isOutZDir>` indicate if the the "In" or the "Out" are on the z-axis (Vertical) or the x-axis (Horizontal).
`<isInPosDir>` and `<isOutPosDir>` indicate if the the "In" or the "Out" are on the positive (Left, Top) side of the axis.


### Parameters
`<SpaceCorner>(int,0,int)</SpaceCorner>`

This is the location of the bottom left corner of the labyrinth as it will spawn on the map. The placement of this point should take into consideration the values of `<SpaceVector>` and `<MapSize>` as its x and z values should be less than the x and z values of both.  This value takes in what is called an IntVec3 which is a 3D vector with integer(whole numbers) components. The first int represents the x-value (horizontal) of the location, the third value represents the z-value (vertical) of the location. The parenthesis are necessary as well as the 0 value in the middle for the y-value.


`<SpaceVector>(int,0,int)</SpaceVector>`

This is the location of the top right corner of the labyrinth as it will spawn on the map. The placement of this point should take into consideration the values of `<SpaceCorner>` and `<MapSize>` as its x and z values should be less than the x and z values of `<MapSize>` but greater than the values of `<SpaceCorner>`. This value takes in what is called an IntVec3 which is a 3D vector with integer(whole numbers) components. The first int represents the x-value (horizontal) of the location, the third value represents the z-value (vertical) of the location. The parenthesis are necessary as well as the 0 value in the middle for the y-value.


`<PathWidth>int</PathWidth>`

This whole positive, non-zero value represents the resultant path width within a labyrinth. The path width is used to scale the labyrinth given the size as defined by `<SpaceCorner>` and `<SpaceVector>` and is used to space hallways as to minimize path breaches. Overall, the width of the hallways on the map in cells will be this value times two, plus one. 


`<MapSize>(int,1,int)</MapSize>`

This indicates the total size of the map that the labyrinth will spawn on. Labyrinths cannot be spawned onto existing maps (yet...). Multiple labyrinths can be spawned into one map using the `<IsLinked>` function. The sizing of the map should take into consideration the values of `<SpaceVector>` and `<SpaceCorner>` as its x and z values should be greater than the x and z values of both. This value takes in what is called an IntVec3 which is a 3D vector with integer(whole numbers) components. The first int represents the max x-value (horizontal) of the map, the third value represents the max z-value (vertical) of the map. The parenthesis are necessary as well as the 1 value in the middle for the y-value.


`<WorldObjName>string</WorldObjName>`

This is the `<defName>` of the WorldObjectDef that the MapGeneratorDef and GenStepDef. This allows for the individualization of MapGenerator Defs as well as control over the world map icon of the labyrinth map.


`<IsLinked>bool</IsLinked>`

If the Labyrinth is the head labyrinth in a chain of linked labyrinths from `<LinkedLabyrinthDefNames>`. All linked labyrinths will spawn in to the head labyrinth's map. The positions and sizes of ALL of the linked labyrinths should be considered in the Head Labyrinth's `<MapSize>` as well its own size and position to avoid overlapping spawns (unless desired... play with it and see).  


`<LinkedLabyrinthDefNames><li>string</li></LinkedLabyrinthDefNames>`

This is a list of the `<defName>`'s of other LabyrinthDefs that are linked with this LabyrinthDef as the Head. When generated a linked labyrinth cannot be the head of of a new chain, its values of `<IsLinked>` and `<LinkedLabyrinthDefNames>` are not read. LabyrinthDefs can still be generated independently and repeatedly regardless of being on another LabyrinthDef's link list.


`<TargetBiome>string</TargetBiome>`

This represents the biome that the labyrinth map will spawn on. When generating a map, the utility does a random walk algorithm to place the world object on, this value limits the walk to end only on the target biome.


`<StepsAway>int</StepsAway>`

This represents the minimal number of steps away the labyrinth will spawn on the world from the tile of the spawner. When generating a map, the utility does a random walk algorithm to place the world object on, this value sets the minimal number of steps.


### Definitions
`<BlockDefName>string</BlockDefName>`

This is the `<defName>` of the ThingDef that will be spawned into the the labyrinth as blockers unless overridden by `<UseBlockFloors>`. Intended for use with the "Wall" defName but you can try to throw other stuff into it to see what happens. You can designate it spawn rough stone walls with the defName of the raw resource, eg: "Slate" or "Limestone". 


`<FloorDefName>string</FloorDefName>`

This is the `<defName>` of the TerrainDef that will be spawned into the labyrinth as the main path and also on the area outside of path with `<isShellFloored>`. 


`<DoorDefName>string</DoorDefName>`

The `<defName>` of the ThingDef that will be spawned into the enterance and exits of the labyrinth using `<isOutDoored>`.

 
`<BlockStuffDefName>string</BlockStuffDefName>`

The `<defName>` of the stuff that the `<BlockDefName>' is made of. Unused if `<BlockDefName>` is a rough stone wall.


`<FloorBlockDefName>string</FloorBlockDefName>`

This is the `<defName>` of the TerrainDef that will be spawned into the labyrinth as blockers by `<UseBlockFloors>`.


`<DoorStuffDefName>string</DoorStuffDefName>`

The `<defName>` of the stuff that the `<DoorDefName>' is made of. eg: "WoodLog"


### Encounters
PrimUtility implements a RPG encounter system to place both loot and enemies into the Labyrinth. This system is based on a RPG spawner thingComp that I developed on another project. More details on the EncounterDef Page.

`<encounterDefNames><li>string</li></encounterDefNames>`

A list of the `<defName>` of the EncounterDefs that will be spawned into the labyrinth at points of interest (dead ends).


`<lootDefNames><li>string</li></lootDefNames>`

Obsolete as loot drops are handled inside of the EncounterDef now. Avoid use as it is likely to be removed.