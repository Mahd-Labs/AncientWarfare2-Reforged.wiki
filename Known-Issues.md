# Known Issues and What Is Not In Yet

## Not in this beta yet

- **Research:** the research book and research station are still in the game, but they do nothing. No recipe needs research, and their tooltips say so. What becomes of research is not decided yet.
- **Higher tiers:** promotion goes up to tier 3. Magic and clockwork (tier 4), the places in the world that unlock them, and the portal are planned. Tier 4 can already be set for testing, with the creative controls or `/awnpctier`.
- **Potions:** NPCs don't pick up, drink or throw potions yet.
- **Carry slots:** NPCs don't have their own slots for travel food and potions yet, and there is no refill switch for them.
- **Siege weapons, their parts and most of their ammunition** still need the engineering station.
- **Siege engineers** have no spawner recipe in this beta.
- **Not ported from 1.12 at all:** mobile siege weapons, boats, the battering ram, the chest cart, vehicle upgrades and vehicle armour.

## Known issues in the beta

- **Numbers aren't balanced yet:** tier bonuses, level caps, promotion timing and arrow rates are first values, all in the config.
- **Farmer's Delight:** the crop farm harvests tomato vines by breaking and replanting them. To pick tomatoes and keep the vine, put a fruit farm over them instead.
- **Other mods' fruit:** right-click picking is new and finds fruit by itself. Some mods' fruit may still be missed. Tell us which.
- **The quarry's throw-away slots** match exact items only. Matching by kind (for example "all stone") comes later.
- **The worksite's Workers tab** lists only workers in loaded chunks.
- **The Warehouse Port shows other mods at most 54 slots**, one stack of each kind. For AE2 or Refined Storage 2, use the Network Link.
- **FTB Teams** support is new and untested with real players. See [[Compatibility]].
- **FTB Teams and conquest:** conquests count for every member of an FTB Teams party. It has not yet been tried in a game with FTB Teams installed.
- **Versions:** a beta 3 server refuses beta 1 and 1.0.x clients when they connect (and a beta 3 client is refused by those servers). Beta 2 and beta 3 work together.
  - A player still on beta 2 sees a locked chest that is not a full block break at normal speed and then come back.
  - A beta 3 player on a beta 2 server gets no message when clicking a locked chest.
- **Town borders** at a very low render distance (4 chunks): seen from outside, the far half of a large box may not be drawn. At render distance 12 the whole box is drawn.
- **NPCs tab:** an NPC in an unloaded chunk is shown where it was when its chunk unloaded, not where it is now, and only once it has unloaded after the update.
  - **Find** has not been tried for an FTB Teams ally's NPCs, nor with shader packs.
- **Recruits:**
  - Recruits come with empty hands and no armour. Equip them like any soldier or archer.
  - The warehouse that pays for a recruit is looked for only in the loaded parts of the capital.
  - Ability cooldowns are not saved: a recruit that loads again starts with its ability ready.
  - With `sapper_charge_fire` on, a fire from the satchel charge can spread like any fire, also into protected areas.
  - With Ars Elemental, Envenom from a Wizard only puts Poison on again: its casts come too far apart for Venom. See [[Capital recruits|Capital-recruits]].
- **Structures from missing mods:** the stand-ins were tried with only a few mods installed, Ice and Fire Community Edition among them. Most other mod combinations have not been tried in a game.
  - Creatures' hands and armour, traders and chests with their own loot settings get plain stand-in items of the same kind, not loot.
- **Survival builds:** removing a mod while a drafting station is still collecting its resources has not been tried, and the station may then wait forever. Cancel it if that happens.
- **`/awtown generate`** was tried on flat test worlds and on a normal overworld, on a server and in single player. Large towns on steep or wet ground, the Nether, the End, and the Empire and Undead capitals made by the command have not been tried.
- **Protection** was tried with teams and with allies. A real FTB Teams ally has not been tried.
- **Fleeing workers** don't outrun a monster that chases them. It will usually catch them. Guards and walls keep them alive.
- **Screens** were checked mostly at GUI scales 2 and 3, in English and German. Tell us if anything overlaps or is cut off at your scale or in your language.
- **German** texts are new and not yet read by a native speaker. Faction NPC names and some admin screens are still in English.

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
