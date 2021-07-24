# OVERVIEW
This block can craft things automatically on a production line scale.

## REQUIREMENTS
- ### REQUIRED
    - Place block the direction you want it to face, (it faces the player when its placed)
    - Place a chest on the right side and the left side of the block.
    
- ### OPTIONAL
    - Place a Remote Item Teleporter on the top of the block to connect output items to external storage or next crafting system.

## TOGGLE ON/OFF
You can toggle the block on or off by right-clicking the side of the block with the light. The light will turn red when off, or green when its on.

## RECIPES
- ### CRAFTING
    - Crafting will happen when all of the items in the crafting grid have 2 or more items in the stack.

- ### RECIPE PAGE 
    - PAGE: [Auto Crafting Machine Recipes](https://github.com/northwesttrees-gaming/NWTG-Automation/wiki/Auto-Crafting-Machine-Recipes)

# SETTINGS
## VISUAL SETTINGS
| SETTING | VALUE |
| --- | --- |
| Block model | Normal |
| Block rotation | Player-side N/E/S/W |
| Has waterlogging | False |
| Transparency | Solid |
| Transparent parts | False |
| Connected sides | False |
| Hide fluid  when submerged | False |
| Tint index | No tint |
| Block item tinted | False |
| Block base | Default basic block |
| Uses custom item texture | False |
| Uses custom  particle texture | False | 

## BOUNDIN BOX SETTINGS
| LOWER POS | UPPER POS |
| --- | --- |
| 0, 0, 0 | 16, 16, 16 |

## BASIC SETTINGS
| SETTING | VALUE |
| --- | --- |
| GUI name | Auto Crafting Machine |
| Material | Iron |
| Creative tab | NWTG Automation Tab |
| Block Sound | Metal |
| Hardness | 5.0 |
| Resistance | 6.0 |
| Slipperiness | 0.6 |
| Jump factor | 1.0 |
| Speed factor | 1.0 |
| Luminance | 0.0 | 
| Light opacity | 255 |
| Has gravity | False |
| Can walk through the block | False |
| Emissive rendering | False |
| Drop Item | Auto Crafting Machine (Off) |
| Drop amount | 1.0 |
| Creative pick item | Auto Farming Machine (Off) |
| Tool able to destroy it | Pickaxe |
| Harvest level | 2 (Iron Tools) |
| Is unbreakable | False |
| Is replaceable | False |

## ADVANCED SETTINGS
| SETTING | VALUE |
| --- | --- |
| Tick rate | 5 |
| Ticks randomly | False |
| Map color | Iron |
| Plants can be placed on this block | False |
| Beacon color | None |
| Is block like a ladder | False |
| Does redstone connect to this block | False |
| Enchantment power bonus | 0.0 |
| Block flammability | 0.0 |
| Fire spreading speed | 0.0 |
| Block reaction to being pushed | Blocked |
| AI path mode type | Default |
| Random model offset | None |
| Has particles | False |
| Particle type | N/A |
| Particle spawn shape | N/A |
| Particle spawning radius | N/A |
| Average particle amount | N/A |

## TILE ENTITY SETTINGS
| SETTING | VALUE |
| --- | --- |
| Is Tile entity | True |
| GUI bound to this block | Auto Crafting Machine Inventory |
| Open bound GUI on right-click | False |
| Size of inventory | 10 |
| Max stack size | 64 |
| Drop items when block broken | True |
| Comparator output | False |
| Slots hoppers can't take from | 10 |
| Slots hoppers can't add to | 10 |

# TAGS
| TAG NAME | USE |
| -- | -- |
| nwtg_automation/items/auto_crafting_machine | Cross mod support. |
| nwtg_automation/blocks/auto_crafting_machine | Cross mod support & Remote Item Teleporter script. |

# NBT
| NBT NAME | USE |
| --- | --- |
| RitTimer | Controls the crafting speed for pulling items out of the inventory. |
| CraftingSlot | Controls the input slot selection for each cycle. |