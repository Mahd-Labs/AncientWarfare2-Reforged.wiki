# Known Issues and What Is Not In Yet

## Not in 2.0.0

- **Research:** the research book and research station are still in the game, but they have no function and cannot be crafted. No recipe needs research. Their tooltips and their JEI page say so. Quills and research notes have no function either: no recipe, no trader, and loot tables no longer give them.
- **Higher tiers:** promotion goes up to tier 3, and nothing in survival gives tier 4. Tier 4 can be set for testing, with the creative controls or `/awnpctier`.
- **Potions:** NPCs don't pick up, drink or throw potions.
- **Carry slots:** NPCs don't have their own slots for travel food and potions, and there is no refill switch for them.
- **Siege weapons, their parts and most of their ammunition** still need the Engineering Bench.
- **Siege engineers** have no spawner recipe in 2.0.0.
- **Not ported from 1.12 at all:** mobile siege weapons, boats, the battering ram, the chest cart, vehicle upgrades and vehicle armour.

## Known issues

- **Farmer's Delight:** the crop farm harvests tomato vines by breaking and replanting them. To pick tomatoes and keep the vine, put a fruit farm over them instead.
- **Other mods' fruit:** right-click picking is new and finds fruit by itself. Some mods' fruit may still be missed. Missed fruit is welcome as an issue.
- **The quarry's throw-away slots** match exact items only.
- **The worksite's Workers tab** lists only workers in loaded chunks.
- **The Warehouse Port shows other mods at most 54 slots**, one stack of each kind. For AE2 or Refined Storage 2, use the Network Link.
- **FTB Teams:** allies get no Find and see none of your NPCs in your town hall. See [[Compatibility]].
- **Versions:** a 2.0.0 server refuses beta 1 and 1.0.x clients when they connect (and a 2.0.0 client is refused by those servers). Beta 2, beta 3 and 2.0.0 work together. Give everyone the 2.0.0 file.
  - A player still on beta 2 sees a locked chest that is not a full block break at normal speed and then come back.
  - A player on 2.0.0 or beta 3 on a beta 2 server gets no message when clicking a locked chest.
- **Town borders** at a very low render distance (4 chunks): seen from outside, the far half of a large box may not be drawn. At render distance 12 the whole box is drawn.
- **NPCs tab:** an NPC in an unloaded chunk is shown where it was when its chunk unloaded, not where it is now, and only once it has unloaded after the update.
- **Recruits:**
  - Recruits come with empty hands and no armour. Equip them like any soldier or archer.
  - The warehouse that pays for a recruit is looked for only in the loaded parts of the capital.
  - Ability cooldowns are not saved: a recruit that loads again starts with its ability ready.
  - With `sapper_charge_fire` on, a fire from the satchel charge can spread like any fire, also into protected areas.
  - With Ars Elemental, Envenom from a Wizard only puts Poison on again: its casts come too far apart for Venom. See [[Capital recruits|Capital-recruits]].
- **Structures from missing mods:** the stand-ins work with Ice and Fire Community Edition, Farmer's Delight, Pam's HarvestCraft 2, Mekanism and Applied Energistics 2 installed. Other mod combinations are untested.
  - Creatures' hands and armour, traders and chests with their own loot settings get plain stand-in items of the same kind, not loot.
- **Survival builds:** when a mod is removed while a drafting station is still collecting its resources, the station waits forever for the lost item and its Needs tab does not show it. Press Stop, then press it again within 3 seconds, to free the station. Items it used so far are lost.
- **`/awtown generate`** works in the overworld, also on steep or wet ground and for capitals. With the mod's structure generation on, many sites are refused with "A structure or town is in the area ... or within 25 blocks of it", because loading the site also generates structures there. In the Nether it always refuses with "No ground". In the End it builds, but it clears the land above the town, and a town near 0 0 clears the middle of the main island. Use it there only where that does no harm.
- **Faction NPCs guard their chests:** a chest that came with a generated structure stays closed to every player in survival, the owner and allies included, while an armed faction NPC is alive inside that structure's area. The nearest one glows for a moment. Clear them out first. Spawners in a capital can bring new ones.
- **Walled towns from a 1.0.x world:** a flag you claimed in 1.0.x does not count for the town's new capital hall. Claim the hall too. See [[Conquest]].
- **Terrain blending:** on steep sites a wall of several blocks can remain at a structure's edge, where the bank is too high to step down within the border. At a shore the cut can end in a straight edge, because blocks next to water are left standing.
- **Towns by a lake:** a lake outside a town whose surface is above the town's ground can still flow in over the town's edge. Where the ground around a town is cut below the level of a nearby lake, the cut ring is filled with water up to that lake's level, also where it was dry land. So new pools can appear in a town's area, outside its walls. The 1.12 mod did the same.
- **A second player at a capital** before it is claimed: its chests stay locked for that player.
- **Fleeing workers** don't outrun a monster that chases them. It will usually catch them. Guards and walls keep them alive.
- **Screens:** text may overlap or be cut off at GUI scales other than 2 and 3. Such cases are welcome as issues.
- **Translations:** German, French, Dutch, Russian, Japanese, Simplified Chinese and Traditional Chinese have an entry for every English key of the game text. Translations added or changed in 2.0 were machine translated and have not been read by native speakers. Corrections are welcome as issues.
- **English in every language:** some admin screens, the siege engine item tooltip and a few chat messages. The descriptions on the settings screen are in English too.

## Kept from the original on purpose

- **Siege weapons:** with mouse aim on (key C, on by default), R and F seem to do nothing, because the mouse sets pitch or power every tick. The ammunition count shown is one lower than what is loaded after a shot, and the last round of a stack is fired only after the inventory is touched.
- **Worksites** don't push items out by themselves. Their Sides tab maps block faces to their slots for hoppers and pipes.
- **Torque distributors** only take input from the back.
- **Faction cavalry and mounted archers** made with `/summon` have no horse. Add `{horseLives:1b}` to the command and they ride a horse from the start. The ones from structure spawners have their horses.

## Other differences from 1.12

- Some sounds of the original are silent or replaced, because sound files of unclear origin were removed. Some NPC sounds now use Minecraft's own sounds. The protection-flag claim and many structure ambience sounds are silent.
- Some textures differ slightly from the original, where pixels copied from Minecraft were redrawn or replaced.
- In Minecraft 1.21 a rider's body follows its horse, so an NPC that looks sideways sits turned on its horse.

## Reporting a problem

Open an issue at https://github.com/Mahd-Labs/AncientWarfare2-Reforged/issues, not with the original authors. Please include:

- what you did, what you expected and what happened,
- which build, single player or server, new or existing world, and which other mods,
- `logs/latest.log` (and `logs/debug.log` if you have it) from the side where it happened, and any file from `crash-reports/`,
- a screenshot for anything visual, and the coordinates (F3) for a structure or town.

For a worksite that skips something, paste its status line or the log line.

---
Back to [[Home]]
