# Getting Started

This page takes you from nothing to a first working farm. In 2.0 nothing needs research: every recipe below works from the start. Most of them use the ordinary crafting table.

## 1. A town hall

The town hall feeds and houses the NPCs in its reach. Place it where your town will be.

- **Recipe:** stone bricks in the four corners, a chest in the centre, logs left and right of it and below it. The top middle stays empty.
- Its screen has a **Hall** tab (name, range and food stock), a **Scout** tab, an **NPCs** tab and a **Deaths** tab.
- The range starts at the server's `town_hall_max_range` (100 by default). Each conquest lets you set it 10 blocks higher, up to 300. See [[Conquest]].
- Put food into its food stock. Rotten flesh doesn't count.

More on the [[Town Hall and Beds|Town-Hall-and-Beds]] page.

## 2. A food bundle

Every NPC spawner needs a food bundle.

- **Recipe (shapeless):** any four foods. The same food twice is fine.
- Raw meat, raw fish and foods that can poison you don't count, nor does the ominous bottle.

## 3. Your first worker

Workers cost one gold ingot, a food bundle and the tool that names their class.

| Worker | Its item | Works at |
|---|---|---|
| Farmer | wooden hoe | crop farm, fruit farm, animal farm, fish farm |
| Lumberjack | wooden axe | tree farm |
| Miner | wooden pickaxe | quarry |
| Craftsman | wooden hammer | auto crafting, the warehouse, the structure builder, the hand-cranked generator |

- **Recipe:** a gold ingot top left, the food bundle top right, and the class item bottom right.
- The item is used up. **The NPC arrives empty-handed:** give it its tool yourself (open its screen and put the tool in its hand), or let a [[Warehouse Armoury|Warehouse-Armoury]] do it.
- **To place it:** hold the spawner and right-click a block. The NPC appears there and belongs to you.
- A worker without its tool says "Needs a tool" on its screen and "Idle: no tool in hand" in the [[look-at panel|Commanding-NPCs]].

Fighters cost two gold. See [[NPCs]] for every class.

## 4. Your first worksite: a crop farm

- **Recipe:** planks across the top row. A wooden gear, an iron hoe and a wooden gear across the middle. Plank, chest, plank across the bottom.
- **A wooden gear** is made from four sticks in the corners and one plank in the centre.
- Place it, then put **seeds** in its Seeds slots. Bone meal is optional.
- Its area starts at 5 x 4 blocks. Move and size it in the **Bounds** tab. Size upgrades make it larger.
- A farmer with a hoe finds the farm by itself if it is within its town hall's range. You can also send it there with the command baton or a Work Pointer (see [[Commanding NPCs|Commanding-NPCs]]).
- The farm needs energy to work. A worker at the block gives it energy, and so does power from a generator. Without either it says "Waiting for a worker".
- Its harvest goes into its **Output** slots. Empty them yourself, with a hopper or with a courier. When they are full the farm stops and says "Output full".

If the farm does nothing, the status line at the bottom of its screen says why. See [[Worksites#why-a-worksite-is-idle|Worksites]].

## 5. Food for your NPCs

- NPCs in a town hall's range eat from its food stock.
- An **upkeep order** names another chest as the place an NPC takes its food from.
  - **Recipe:** black dye, paper and a plank, in a column.
  - Hold the order, look at the chest and press **Z** (the default key for "Alt. Item Function 1") to add it. Then put the order in the NPC's upkeep slot.
- A hungry NPC with no food says "Hungry: no food" in the look-at panel.

## 6. Next steps

- More workers and worksites: [[Worksites]].
- Somewhere to store what they make: the [[Warehouse]].
- Guards: soldiers and archers, see [[NPCs]] and [[Warehouse Armoury|Warehouse-Armoury]].
- Command them with the baton and its command wheel: [[Commanding NPCs|Commanding-NPCs]].

---
Back to [[Home]]
