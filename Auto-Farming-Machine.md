# OVERVIEW
The block will harvest blocks in a (9 by 9) area on the same Y level as the machine block. After its done harvesting depending on the crop type it will replant at the starting stage once again. Right-clicking the face with the light will toggle the block on or off. Use the first slot on the left side (slot 0) to select what crops to harvest. The center slot (slot 1) will be used for seed items, and the slot on the right (slot 2) is used for main crop resources (fruit).

## RECIPES
### HOW TO CRAFT
> #### CRAFTING TABLE
> ![Auto Farming Machine Recipe](https://i.imgur.com/Js9LlsZ.png)

## TOGGLE ON/OFF
You can toggle the block on or off by right-clicking the side of the block with the light. The light will turn red when off, or green when its on.

## RIT SUPPORT
You can place a Random Item Teleporter on top of the block to pull items from the crafting table output slot to the RIT for later use elsewhere.

## HARVEST DISTRIBUTION
As of 0.2.0, better mechanics have been added for the block. slots have been broken up into 4 main groups.
- Slot 0 is used for the mode to detect what blocks to harvest.
- Slot 1 is now used for replanting items this will be important in the future.
- Slot 2 is used for output seeds, some seeds are stored in the replanting slot.
- Slot 3 is used for output crops, some crops are stored in the replanting slot.

| ``0`` MODE ITEM | ``1`` REPLANTING | ``2`` SEEDS | ``3`` FRUIT |
| --- | --- | --- | --- |
| Bamboo | None | None | ``x1`` Bamboo |
| Beetroot Seeds | ``x1`` Beetroot Seeds | ``x1 to x2`` Beetroot Seeds | ``x1`` Beetroot |
| Cactus | None | None | ``x1`` Cactus |
| Carrot | ``x1`` Carrots | None | ``x1 to x2`` Carrot |
| Cocoa Beans | ``x1`` Cocoa Beans | None | ``x2`` Cocoa Beans |
| Kelp | None | None | ``x1`` Kelp |
| Melon Seeds | None | None | ``x3 to x7``  Melon Slices |
| Nether Wart | ``x1`` Nether Warts | None | ``x2`` Nether Wart |
| Potato | ``x1`` Potatoes | None | ``x1 to x2`` Potato |
| Pumpkin Seeds | None | None | ``x1`` Pumpkin |
| Sugarcane | None | None | ``x1`` Sugarcane |
| Sweet Berry | None | None | ``x3`` Sweet Barry |
| Wheat Seeds | ``x1`` Wheat Seeds| ``x1 to x2`` Wheat Seeds | ``x1`` Wheat |

## TAGS
### ELEMENT TAGS (BLOCK)
> ADDED IN 0.2.0
- forge:nwtg_automation/blocks/auto_farming_machine
- forge:nwtg_automation/blocks/auto_farming_machine_off
- forge:nwtg_automation/blocks/auto_farming_machine_on

### ELEMENT TAGS (ITEM)
> ADDED IN 0.2.0
- forge:nwtg_automation/items/auto_farming_machine
- forge:nwtg_automation/items/auto_farming_machine_off
- forge:nwtg_automation/items/auto_farming_machine_on

### CROP TAGS (BLOCK)
> TO BE ADDED
- forge:nwtg_automation/blocks/auto_farming/wheat_crop
- forge:nwtg_automation/blocks/auto_farming/beetroot_crop
- forge:nwtg_automation/blocks/auto_farming/carrot_crop
- forge:nwtg_automation/blocks/auto_farming/potato_crop
- forge:nwtg_automation/blocks/auto_farming/sugarcane_crop
- forge:nwtg_automation/blocks/auto_farming/cocoa_crop
- forge:nwtg_automation/blocks/auto_farming/pumpkin_crop
- forge:nwtg_automation/blocks/auto_farming/melon_crop
- forge:nwtg_automation/blocks/auto_farming/kelp_crop
- forge:nwtg_automation/blocks/auto_farming/bamboo_crop
- forge:nwtg_automation/blocks/auto_farming/nether_wart_crop
- forge:nwtg_automation/blocks/auto_farming/sweet_berry_crop

### CROP FRUIT TAGS (ITEMS)
> TO BE ADDED
- forge:nwtg_automation/items/auto_farming/wheat_fruit
- forge:nwtg_automation/items/auto_farming/beetroot_fruit
- forge:nwtg_automation/items/auto_farming/carrot_fruit
- forge:nwtg_automation/items/auto_farming/potato_fruit
- forge:nwtg_automation/items/auto_farming/sugarcane_fruit
- forge:nwtg_automation/items/auto_farming/cocoa_fruit
- forge:nwtg_automation/items/auto_farming/pumpkin_fruit
- forge:nwtg_automation/items/auto_farming/melon_fruit
- forge:nwtg_automation/items/auto_farming/kelp_fruit
- forge:nwtg_automation/items/auto_farming/bamboo_fruit
- forge:nwtg_automation/items/auto_farming/nether_wart_fruit
- forge:nwtg_automation/items/auto_farming/sweet_berry_fruit

### CROP SEED TAGS (ITEMS)    
> TO BE ADDED
- forge:nwtg_automation/items/auto_farming/wheat_seed
- forge:nwtg_automation/items/auto_farming/beetroot_seed
- forge:nwtg_automation/items/auto_farming/carrot_seed
- forge:nwtg_automation/items/auto_farming/potato_seed
- forge:nwtg_automation/items/auto_farming/sugarcane_seed
- forge:nwtg_automation/items/auto_farming/cocoa_seed
- forge:nwtg_automation/items/auto_farming/pumpkin_seed
- forge:nwtg_automation/items/auto_farming/melon_seed
- forge:nwtg_automation/items/auto_farming/kelp_seed
- forge:nwtg_automation/items/auto_farming/bamboo_seed
- forge:nwtg_automation/items/auto_farming/nether_wart_seed
- forge:nwtg_automation/items/auto_farming/sweet_berry_seed

### CRAFTING TABLE TAGS (ITEM)
> ADDED IN 0.2.0
- forge:nwtg_automation/items/dispenser
- forge:nwtg_automation/items/hoes
- forge:nwtg_automation/items/machine_block

## NBT TAGS
- Random Numbers can be controlled by using the "Randoms" string value.
- Use a capital T letter to enable random numbers, or use F to disable it.
- The number after the letter is to control the range if enabled e.g. ~4
- The count of the slot will be the minimum value of the range.
- The exact formula is ( [ ROUND ( [ RANDOM ] * [ RANGE ] ) ] + [ Slot Count ] )
- There needs to be 6 characters for random numbers to work.
- When using F (false) set the range to 0 (F0T1F0)

| CROP | TAG | GROUP | TYPE | DEFUALT |
| --- | --- | --- | --- | --- |
| Bamboo | BlockBambooRandoms | Block | String | F0F0F0 |
| Bamboo | BlockBambooSlot1Count | Block | Number | 0 |
| Bamboo | BlockBambooSlot2Count | Block | Number | 0 |
| Bamboo | BlockBambooSlot3Count | Block | Number | 1 |
| Beetroot | BlockBeetrootRandoms | Block | String | F0T1F0 |
| Beetroot | BlockBeetrootSlot1Count | Block | Number | 1 |
| Beetroot | BlockBeetrootSlot2Count | Block | Number | 1 |
| Beetroot | BlockBeetrootSlot3Count | Block | Number | 1 |
| Cactus  | BlockCactusRandoms | Block | String | F0F0F0 |
| Cactus | BlockCactusSlot1Count | Block | Number | 0 |
| Cactus | BlockCactusSlot2Count | Block | Number | 0 |
| Cactus | BlockCactusSlot3Count | Block | Number | 1 |
| Carrot  | BlockCarrotRandoms | Block | String | F0F0T1 |
| Carrot | BlockCarrotSlot1Count | Block | Number | 1 |
| Carrot | BlockCarrotSlot2Count | Block | Number | 0 |
| Carrot | BlockCarrotSlot3Count | Block | Number | 1 |
| Cocoa Beans | BlockCocoaRandoms | Block | String | F0F0F0 |
| Cocoa Beans | BlockCocoaSlot1Count | Block | Number | 1 |
| Cocoa Beans | BlockCocoaSlot2Count | Block | Number | 0 |
| Cocoa Beans | BlockCocoaSlot3Count | Block | Number | 2 |
| Kelp | BlockKelpRandoms | Block | String | F0F0F0 |
| Kelp | BlockKelpSlot1Count | Block | Number | 0 |
| Kelp | BlockKelpSlot2Count | Block | Number | 0 |
| Kelp | BlockKelpSlot3Count | Block | Number | 1 |
| Melon | BlockMelonRandoms | Block | String | F0F0T4 |
| Melon | BlockMelonSlot1Count | Block | Number | 0 |
| Melon | BlockMelonSlot2Count | Block | Number | 0 |
| Melon | BlockMelonSlot3Count | Block | Number | 3 |
| Nether Wart | BlockkWartRandoms | Block | String | F0F0F0 |
| Nether Wart | BlockWartSlot1Count | Block | Number | 1 |
| Nether Wart | BlockWartSlot2Count | Block | Number | 0 |
| Nether Wart | BlockWartSlot3Count | Block | Number | 2 |
| Potato | BlockPotatoRandoms | Block | String | F0F0T1 |
| Potato | BlockPotatoSlot1Count | Block | Number | 1 |
| Potato | BlockPotatoSlot2Count | Block | Number | 0 |
| Potato | BlockPotatoSlot3Count | Block | Number | 1 |
| Pumpkin | BlockPumpkinRandoms | Block | String | F0F0F0 |
| Pumpkin | BlockPumpkinSlot1Count | Block | Number | 0 |
| Pumpkin | BlockPumpkinSlot2Count | Block | Number | 0 |
| Pumpkin | BlockPumpkinSlot3Count | Block | Number | 1 |
| Sugarcane | BlockSugarcaneRandoms | Block | String | F0F0F0 |
| Sugarcane | BlockSugarcaneSlot1Count | Block | Number | 0 |
| Sugarcane | BlockSugarcaneSlot2Count | Block | Number | 0 |
| Sugarcane | BlockSugarcaneSlot3Count | Block | Number | 1 |
| Sweet Berry | BlockSweetBerryRandoms | Block | String | F0F0F0 |
| Sweet Berry | BlockSweetBerrySlot1Count | Block | Number | 0 |
| Sweet Berry | BlockSweetBerrySlot2Count | Block | Number | 0 |
| Sweet Berry | BlockSweetBerrySlot3Count | Block | Number | 3 |
| Wheat | BlockWheatRandoms | Block | String | F0T1F0 |
| Wheat | BlockWheatSlot1Count | Block | Number | 1 |
| Wheat | BlockWheatSlot2Count | Block | Number | 1 |
| Wheat | BlockWheatSlot3Count | Block | Number | 1 |