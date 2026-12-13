# Worksites

A worksite is a block that does one job over an area: farming, cutting trees, digging, crafting. It works when it has energy: a worker of the right job standing at it, or torque from a generator (see [[Torque Power|Torque-Power]]).

## The kinds

All farm-type worksites have the same recipe shape: planks across the top. A wooden gear, the item below and a wooden gear across the middle. Plank, chest, plank across the bottom.

| Worksite | Middle item | Worker | What it does | Its slots |
|---|---|---|---|---|
| Crop farm | iron hoe | farmer | tills, plants and harvests crops | Seeds, Bone meal, Output |
| Tree farm | iron axe | lumberjack | plants saplings and cuts trees | Saplings, Bone meal (saplings grow faster) or shears (each sheared leaf goes into the farm as a leaf block, no sapling from it), Output |
| Fruit farm | apple | farmer | picks fruit (also cocoa beans and fruit from other mods) and plants what is in To plant | To plant, Output |
| Animal farm | iron sword | farmer | breeds, milks, shears and culls animals | Feed (wheat, seeds, carrots, potato, beet), Tools (bucket: milk, shears: wool), Output |
| Fish farm | fishing rod | farmer | catches fish or ink sacs from water in its area | Output |
| Quarry | iron pickaxe | miner | digs its area down | Throw away, Output |
| Auto Crafting Table | crafting table (iron ingot below, chest above) | craftsman | crafts a set recipe from its input | recipe, input, output |

- **A Wooden Gear Set:** four sticks in the corners and one plank in the centre.
- **The worker needs its tool** in hand: a hoe for farms, an axe for the tree farm, a pickaxe for the quarry, a hammer for crafting.

## The worksite screen

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/crop_farm_after.png" width="420" alt="Crop farm screen">

Every worksite screen has tabs along the top:

- **Farm** (Quarry on the quarry): its slots and what it is doing.
- **Workers:** who works here (see below).
- **Sides:** which face of the block reaches which slots, for hoppers and pipes.
  - The faces are named Top, Bottom, Front, Back, Left and Right as seen from behind the block, each with the compass direction it points.
  - Worksites don't push items out by themselves: use a hopper, a pipe or a courier.
  - By default every worksite gives its **Output** through its **bottom** face. Crop, tree and fruit farms take what they plant through the front. Crop, tree and fruit farms take bone meal through the top, and the tree farm takes shears there too. The animal farm takes feed through the front and tools through the top. The Auto Crafting Table gives its output through the bottom and takes input on every other face.
  - A courier uses the side set for that point in its routing order. To empty a worksite, set it to **Down**.
- **Bounds:** the area it works on.
- **Extra tab** on three sites:
  - **Herd** (animal farm): how many grown pigs, sheep, cows and chickens it keeps: 0 to 64 with the buttons. Double-click the number to type more. It kills the rest of the grown ones, and the young stay.
  - **Catch** (fish farm): fishing loot, ink sacs, or both. More water in its area means more catch. The fishing loot includes treasure with the original mod's odds. Items other mods add to the top-level fishing table are not rolled, only those added to the fish, junk and treasure tables.
  - **Depth** (quarry): how many blocks below the block it digs, down to the world bottom.

## Bounds

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/bounds_after.png" width="420" alt="Bounds tab">

- Move the area one block at a time with the arrows. Set **Width** and **Length** with − and +. The area must stay next to the block.
- A new farm or warehouse starts at **5 x 4** blocks, a quarry at 7 x 4. Size upgrades allow larger areas.
- **Crop, tree and fruit farms:** click single blocks in the grid to leave them alone. Click again to put them back.
- **Outline: on / off** shows or hides the area's outline in the world, for everyone. The key "Show work area outlines" (F8) hides all outlines for you alone.
- Changes are saved when the screen closes.

## The Workers tab

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/new_worksite_workers.png" width="420" alt="Workers tab">

- Lists the workers assigned to this site, with level, tier and a button to unassign each, and below them the workers that chose this site by themselves.
- Workers in unloaded chunks are not listed.
- To assign more, use the command baton or a Work Pointer. See [[Commanding NPCs|Commanding-NPCs]].

## Upgrades

Hold an upgrade and right-click the worksite to fit it. A better upgrade of the same kind replaces the old one, which drops next to the block.

| Upgrade | Recipe | Effect |
|---|---|---|
| Medium Bounds | fences across the middle row, string above and below the middle | larger area |
| Large Bounds | fences across the top and bottom rows, string across the middle | larger area still |
| Medium Quarry | planks across the top, fences in the left and right columns below | larger quarry area |
| Large Quarry | as Medium, with iron ingots in the middle column below | larger quarry area still |
| Basic / Intermediate Tool Quality | iron (or diamond) pickaxe, shovel and axe in a row | better tools for the work |
| Advanced Tool Quality | diamond pickaxe, shovel and axe across the middle. Obsidian in the corners and steel ingots top and bottom middle | best tools |
| Lightly / Highly Enchanted Tools | one (or two) enchanted books above three iron ingots | enchanted tools for the work |
| Basic Chunkloader | a simple chunk loader with iron ingots around it (top, left, right, bottom) | keeps the worksite's chunk loaded |
| Quarry Chunkloader | a deluxe chunk loader with iron ingots around it | keeps the quarry's chunks loaded |

## Why a worksite is idle

The status line at the bottom of its screen says what it is doing. Hover it for help. The same text shows in the [[look-at panel|Commanding-NPCs]].

| Status | What to do |
|---|---|
| Working | nothing |
| Nothing to do | its area has no work right now |
| Waiting for a worker | there is work but no energy: a worker at the block, or power from a generator |
| Tool needed: … | put the tool in a worker's hand |
| Nothing to plant: add seeds / add saplings / fill To plant | put items in its planting slots |
| Output full | take items out, or let a courier or hopper empty it |
| No water in the area | fish farms need water inside their area |
| Off: redstone signal | a redstone signal switches it off |
| Blocked, maybe a land claim | breaking or placing a block was refused, possibly by a land-claim or protection mod: claim the area for the owner, or move it |
| A worker can't get here | a worker gave up on the way and tries again after 30 s, then after longer gaps. Give it an order or clear the way to make it try at once |
| Skipping … | another mod's block, animal or loot failed in its own code. See below |
| Resting after an error | something failed while it worked. It rests, then tries again |
| Finished: nothing left to dig | the quarry reached its depth: move the area, or dig deeper |

### Skipping another mod's block

When another mod's block, crop, animal or loot fails in its own code while a worksite works on it, the worksite does not crash. It leaves that thing alone for **1 minute**. If it keeps failing, for 2, then 4, then 5 minutes. A replaced block is worked on again at once. The rest of the area is worked as usual.
- When the whole site has to pause ("Resting after an error"), it rests for the same times.

- The status line says "skipping <name>". Its tooltip names the mod.
- The server log gets one line per kind of block, worded for that mod's bug tracker.

## Quarry throw-away slots

Put one cobblestone, dirt or gravel in a **Throw away** slot (there are 5), and the quarry throws those away instead of filling up and stopping. One of each is enough. They match exact items only.

## Other mods' crops and fruit

- Farms recognise other mods' crops, seeds and saplings through their tags.
- The fruit farm picks fruit that other mods hand out on right-click, for example Pam's HarvestCraft 2 trees, Mama's Herbs and Harvest fruit leaves and Farmer's Delight tomatoes. See [[Compatibility]].
- The crop farm harvests Farmer's Delight tomato vines by breaking and replanting them (a fruit farm picks them and keeps the vine), and plants and harvests rice in water. Rice and its panicle (the top part) are harvested as one plant: the panicle's drops go into the farm, with the farm's fortune, instead of falling beside the plot.

---
Back to [[Home]]
