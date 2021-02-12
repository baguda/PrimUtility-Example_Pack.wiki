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

Okay these don't really represent my best work and may be overhauled soon... The idea is to create entrances and "exits" 

### Parameters
`<SpaceCorner>(int,0,int)</SpaceCorner>`

`<SpaceVector>(int,0,int)</SpaceVector>`

`<PathWidth>int</PathWidth>`

`<MapSize>(int,1,int)</MapSize>`

`<WorldObjName>string</WorldObjName>`

`<IsLinked>bool</IsLinked>`

`<LinkedLabyrinthDefNames><li>string</li></LinkedLabyrinthDefNames>`

`<TargetBiome>string</TargetBiome>`

`<StepsAway>int</StepsAway>`

### Definitions
`<BlockDefName>string</BlockDefName>`
`<FloorDefName>string</FloorDefName>`
`<DoorDefName>string</DoorDefName>`
`<BlockStuffDefName>string</BlockStuffDefName>`
`<FloorBlockDefName>string</FloorBlockDefName>`
`<DoorStuffDefName>string</DoorStuffDefName>`
`<encounterDefNames><li>string</li></encounterDefNames>`
`<lootDefNames><li>string</li></lootDefNames>`
