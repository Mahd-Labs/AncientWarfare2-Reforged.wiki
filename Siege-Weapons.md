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

- **Crafting:** siege weapons and their parts are crafted in the **engineering station**. Most ammunition is too. A few simple kinds (for example 10 kg stone shot) also craft in the ordinary crafting table. No research is needed.
  - **Engineering station recipe:** iron ingots down both sides, planks top middle, a crafting table in the centre, a chest bottom middle.

## The siege weapon screen

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/siege_load_after.png" width="420" alt="Siege weapon, Load tab">
<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/siege_stats_after.png" width="420" alt="Siege weapon, Stats tab">

One screen with three tabs:
- **Load:** its ammunition slots, and **Pack up**, which turns it back into an item. Pack up needs two clicks.
- **Stats:** its values in words, with Yes / No answers and ranges in degrees.
- **Ammo:** every type it fires, with its count. Click one to choose it.
  - You can choose the ammunition here without riding the weapon.
  - While riding, the key "Open Ammo Selection GUI" (V) opens this tab.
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
- There is no spawner recipe for a siege engineer in this beta. Siege engineers you already have, and the one in the creative menu, still work.

## World settings

Server owners can choose, in `ancientwarfare-vehicle.toml`:
- whether shots break blocks (`shots_destroys_blocks`) and start fires (`block_fires`),
- whether shots can hurt friendly NPCs and players (`allow_friendly_fire`, off by default). On, the shots of an NPC crew also hurt NPCs of their own side in their line. Melee and arrows still don't hurt the other NPCs of your side. Your siege engineers are the exception: they take melee and arrows from anyone.

---
Back to [[Home]]
