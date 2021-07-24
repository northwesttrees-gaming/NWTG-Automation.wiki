# MECHANICS
The block will harvest blocks in a (9 by 9) area on the same Y level as the machine block. After its done harvesting depending on the crop type it will replant at the starting stage once again. Right-clicking the face with the light will toggle the block on or off. Use the first slot on the left side (slot 0) to select what crops to harvest. The center slot (slot 1) will be used for seed items, and the slot on the right (slot 2) is used for main crop resources (fruit).

# SUPPORTED CROPS
| MODE ITEM - ( Slot 0 ) | SEEDS - ( Slot 1 ) | FRUIT - ( Slot 2 ) |
| --- | --- | --- |
| Bamboo | None | x1 Bamboo |
| Beetroot Seeds | x2 Beetroot Seeds | x1 Beetroot |
| Cactus | None | x1 Cactus |
| Carrot | x2 Carrots | x1 Carrot |
| Cocoa Beans | x2 Cocoa Beans | x1 Cocoa Beans |
| Kelp | None | x1 Kelp |
| Melon Seeds | None | x3 to x7  Melon Slices |
| Nether Wart | x2 Nether Warts | x1 Nether Wart |
| Potato | x2 Potatoes | x1 Potato |
| Pumpkin Seeds | None | x1 Pumpkin |
| Sugarcane | None | x1 Sugarcane |
| Sweet Berry | x2 Sweet Berries | x1 Sweet Barry |
| Wheat Seeds | x2 Wheat Seeds | x1 Wheat |

# GENERAL INFORMATION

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
| GUI name | Auto Farming Machine |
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
| Drop Item | Auto Farming Machine (Off) |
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
| GUI bound to this block | Auto Farming Machine Inventory |
| Open bound GUI on right-click | False |
| Size of inventory | 3 |
| Max stack size | 64 |
| Drop items when block broken | True |
| Comparator output | False |
| Slots hoppers can't take from | 1,2 |
| Slots hoppers can't add to | 1,2 |

# TAGS
| TAG NAME | USE |
| -- | -- |
| nwtg_automation/items/auto_farming_machine | Cross mod support. |
| nwtg_automation/blocks/auto_farming_machine | Cross mod support & Remote Item Teleporter script. |
| nwtg_automation/items/auto_farming_machine_crafting_seeds | Cross mod support and crafting recipe support. |

# NBT
| NBT NAME | USE |
| --- | --- |
| CropPosX | Used to target the crop block location on the X axis. |
| CropPosY | Used to target the crop block location on the Y axis. |
| CropPosZ | Used to target the crop block location on the Z axis. |
| HarvestCrop | Used to tell the block to harvest or not the crop. |
| Direction | Used to store rotation for some blocks that use rotation. | 