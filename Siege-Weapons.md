# Siege Weapons

Siege weapons are stationary: you place one, load it and fire it, or let an NPC crew man it. The mobile versions, boats, the battering ram, the chest cart, vehicle upgrades and vehicle armour from the 1.12 mod are not part of this port.

## The weapons

- Catapult stand, fixed or turret
- Ballista stand, fixed or turret
- Cannon stand, fixed or turret
- Trebuchet stand, fixed or turret
- Hwacha
- Large (giant) trebuchet

Each comes in **five material levels**, and they fire **51 kinds of ammunition**: stone, iron, pebble, flame, explosive, napalm, cluster, canister and grape shot, ballista bolts, hwacha rockets and arrows.

- **Crafting:** siege weapons and their parts are crafted in the **Engineering Bench**. Most ammunition is too. A few simple kinds (for example 10 kg stone shot) also craft in the ordinary crafting table. No research is needed.
  - **Engineering Bench recipe:** iron ingots down both sides, planks top middle, a crafting table in the centre, a chest bottom middle.
  - The bench shows no list of recipes. Put the ingredients in its grid, in any order. A number like "5 rough wood" means a stack of 5 in one square.

### Recipes for the first weapons

These are the level 1 recipes. Each needs the Engineering Bench.

| Item | Ingredients | Makes |
|---|---|---|
| Rough wood | 1 leather, 7 planks | 8 |
| Torsion unit | 1 iron ingot, 2 sticks, 4 string | 1 |
| Equipment bay | 6 iron ingots, 2 white wool, 2 planks | 1 |
| Turret components | 1 iron ingot, 1 piston, 1 string, 2 redstone | 1 |
| Counterweight unit | 2 iron ingots, 4 cobblestone, 4 string | 1 |
| Powder case | 4 iron ingots, 2 white wool | 1 |
| Rough iron | 8 iron ingots | 8 |
| Catapult stand | 5 rough wood, 3 torsion units, 1 equipment bay | 1 |
| Ballista stand | 5 rough wood, 8 string, 2 torsion units, 1 equipment bay | 1 |
| Trebuchet stand | 8 rough wood, 8 string, 4 leather, 1 counterweight unit, 1 equipment bay | 1 |
| Large trebuchet | 20 rough wood, 24 string, 12 leather, 1 counterweight unit, 1 equipment bay | 1 |
| Hwacha | 4 rough wood, 1 powder case, 1 equipment bay | 1 |
| Cannon stand | 5 rough iron, 2 powder cases, 1 equipment bay | 1 |

- **Turret versions:** the same recipe plus 1 turret components.
- **Higher levels:** the same recipe with a better material in place of the rough wood. Levels 2, 3 and 4 use treated wood, ironshod wood and iron core wood, and level 5 uses rough iron. The cannon goes rough iron, fine iron, tempered iron, minor alloy, major alloy.

### Stone shot

| Item | Ingredients | Makes |
|---|---|---|
| Clay casing | 4 clay, 1 wool of any colour | 8 |
| Stone shot 10 kg | 1 clay casing | 10 |
| Stone shot 15 kg | a stack of 2 clay casings in one square, then ▶ once (page 2 / 2) | 10 |
| Stone shot 30 kg | a stack of 4 clay casings in one square, then ▶ twice (page 3 / 3) | 10 |
| Stone shot 45 kg | a stack of 6 clay casings in one square, then ▶ three times (page 4 / 4) | 10 |

- Clay casing and the bigger shots need the Engineering Bench. Stone shot 10 kg also crafts in the ordinary crafting table.
- **The bigger shots:** put the clay casings in the bench as one stack in one square. The result first shows 10 kg shot, with a page number such as "1 / 2" under it. Press the right arrow (▶) until the last page, and the result turns into the bigger shot. Taking it uses 2, 4 or 6 casings (15, 30 or 45 kg) and gives 10 shot. Casings left over stay in the square: a stack of 4 with 15 kg picked uses 2 and leaves 2. Casings spread over several squares give only 10 kg shot.

## The siege weapon screen

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/siege_load_after.png" width="420" alt="Siege weapon, Load tab">
<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/siege_stats_after.png" width="420" alt="Siege weapon, Stats tab">

- **To place one:** right-click the ground with its item.
- **To open its screen:** sneak and right-click the weapon. A right-click without sneaking climbs on to ride it.
- **E** opens your own inventory, not the weapon's screen.

One screen with three tabs:
- **Load:** its ammunition slots, and **Pack up**, which turns it back into an item. Pack up needs two clicks.
- **Stats:** its values in words, with Yes / No answers and ranges in degrees.
- **Ammo:** every type it fires, with its count. Click one to choose it.
  - You can choose the ammunition here without riding the weapon.
  - While riding, the key "Open Ammo Selection GUI" (V) opens a list of the ammunition types to choose from. It works only once ammunition is loaded.
- When the chosen ammunition runs out, the weapon uses other loaded ammunition (`ammo_fallback`).

## Controls while riding

| Key | Default |
|---|---|
| Fire | Space |
| Aim up / Aim down | R / F |
| Turret left / Turret right | Z / X |
| Turn left / Turn right | A / D |
| Mouse aim on/off | C |
| Previous / next ammunition | T / G |
| Open Ammo Selection GUI | V |

- With **mouse aim** on (the default), the mouse sets pitch or power every tick, so R and F seem to do nothing. Press C to switch mouse aim off.
- The ammunition count shown is one lower than what is loaded after a shot, and the last round of a stack is fired only after the inventory is touched. Both are kept from the original.

## NPC crews

- An owned **siege engineer** finds an unmanned siege weapon within 30 blocks, walks to it and mounts it. Load the weapon so the crew can fire. The engineer needs food.
- Owned crews use ammunition from the weapon (`owned_soldiers_use_ammo`, on by default).
- Crews aim ahead of moving targets. Each crew level removes a share of the scatter, up to half of it. Server owners can switch both off (see [[Configuration]]).
- **Faction crews** hit the factions they are hostile to and spare their own faction and those it is at peace with. A shot that spares someone flies on and can hit an enemy behind. With friendly fire off, your crews spare your own NPCs and friends in the same way.
- There is no spawner recipe for a siege engineer in 2.0.0. Siege engineers you already have, and the one in the creative menu, still work.

## World settings

Server owners can choose, in `ancientwarfare-vehicle.toml`:
- whether shots break blocks (`shots_destroys_blocks`) and start fires (`block_fires`),
- whether shots can hurt friendly NPCs and players (`allow_friendly_fire`, off by default). On, the shots of an NPC crew also hurt NPCs of their own side in their line. Melee and arrows still don't hurt the other NPCs of your side. Your siege engineers are the exception: they take melee and arrows from anyone.

---
Back to [[Home]]
