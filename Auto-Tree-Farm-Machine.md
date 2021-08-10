# OVERVIEW
The Auto Tree Farm Machine is a block that can harvest logs, stems, leaves, wart blocks, and shroomlights from fully grown trees, it can also accept an input on the side of the block to fill the block back up with saplings for replanting.

## CRAFTING TABLE RECIPE
> Works with all three columns.    
> Added in 0.2.0
- #0 AIR
- #1 DISPENCER
- #2 MACHINE BLOCK
- #3 ANY AXE

| SLOT | SLOT | SLOT |
| --- | --- | --- |
| 0 | 1 | 0 |
| 0 | 2 | 0 |
| 0 | 3 | 0 |


## TOGGLE ON/OFF
You can toggle the block on or off by right-clicking the side of the block with the light. The light will turn red when off, or green when its on.

## RIT SUPPORT
You can place a Random Item Teleporter on top of the block to pull items from the machine to a other RIT block for later use elsewhere. There is also a RIT block input slot on the side of the machine allowing for pushing saplings back into the machine to keep a steady supply of saplings for replanting.

## SAPLING PRODUCTION
You can make saplings and spores from leaves and wart blocks using the [Auto Crafting Machine](). After the sapling is crafted it can be sent to a [REMOTE ITEM TELEPORTER]() block on the side of the Auto Tree Farm Machine from the Auto Crafting Machine crafting output face. Spores will have their required block under them placed before the spore is replanted.

## TREE FARMING TIPS
While we have set up the mining speed to be on the fairly slow side this is mainly because you can use more then one Auto Tree Farm Block in the area to make tree farming faster so long as the block is in a 8 block radius from the Auto Tree Farm Machine the tree will be mined.

## RANGE
Trees will be mined in a 16 block radius from the Auto Tree Farm Machine, this gives the total area of the possible area to be 17 wide by 32 tall by 17 long including the center block of machine. A important note is it will not mine any blocks below the Y level of the block so if you want a efficient farm its best to flatten the area around where you plant the saplings.

## FIRST TIME PLANTING
It is required to place the saplings of the type of tree in the location which you want the tree to grow, this means you will need to resources for planting the trees before you can have the machine working. While you are working on obtaining the sapling from the tree also make sure to keep at least one log/stem block, and one leave/wart block as this will be needed in slot 0 and slot 1 for detection and harvesting. It is not required to have saplings put in slot 2 for replanting, however without a sapling for replanting it will not replant the saplings in the same place.

## SHROOMLIGHTS
Shroom lights are treated as leaves and will deposit in the leaves output slot if there is room for them, keep in mind that if you do not hook up a RIT block (Remote Item Teleporter) The leaves will get backlogged really quickly in result halting production quickly as a result.

## HARVEST DISTRIBUTION
- Required slots only required one item to enable that wood type. the output will mine only that selected wood type.

| Slot 0 (Required) | Slot 1 (Required) | Slot 2 (Optional/Replanting) | Slot 3 (Outputs Logs/Stems) | Slot 4 (Outputs Leaves/Wart Blocks/Shroomlights) |
| --- | --- | --- | --- | --- |
| Oak Log | Oak Leaves | Any Sapling/Spore | Logs/Stems | Leaves/Wart Blocks/Shroomlights |
| Spruce Log | Spruce Leaves | Any Sapling/Spore | Logs/Stems | Leaves/Wart Blocks/Shroomlights |
| Birch Log | Birch Leaves | Any Sapling/Spore | Logs/Stems | Leaves/Wart Blocks/Shroomlights |
| Jungle Log | Jungle Leaves | Any Sapling/Spore | Logs/Stems | Leaves/Wart Blocks/Shroomlights |
| Acacia Log | Acacia Leaves | Any Sapling/Spore | Logs/Stems | Leaves/Wart Blocks/Shroomlights |
| Dark Oak Log | Dark Oak Leaves | Any Sapling/Spore | Logs/Stems | Leaves/Wart Blocks/Shroomlights |
| Warped Stem | Warped Wart Block | Any Sapling/Spore | Logs/Stems | Leaves/Wart Blocks/Shroomlights |
| Crimson Stem | Nether Wart Block | Any Sapling/Spore | Logs/Stems | Leaves/Wart Blocks/Shroomlights |

## TAGS
### ELEMENT TAGS (BLOCK)
> ADDED IN 0.2.0
- forge:nwtg_automation/blocks/auto_tree_farm_machine
- forge:nwtg_automation/blocks/auto_tree_farm_machine_off
- forge:nwtg_automation/blocks/auto_tree_farm_machine_on

### ELEMENT TAGS (ITEM)
> ADDED IN 0.2.0
- forge:nwtg_automation/items/auto_tree_farm_machine
- forge:nwtg_automation/items/auto_tree_farm_machine_off
- forge:nwtg_automation/items/auto_tree_farm_machine_on