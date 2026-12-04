# Structures and the Drafting Station

The mod comes with a large pack of structure templates: faction towns, villages, castles, ruins and more: 1484 structure templates and 10 town layouts. It places them in the world as it generates, and lets you build them yourself.

## In your world

- Structures and towns are generated as new chunks are made.
- Many faction structures have a protection flag that you claim to conquer them. See [[Traders and Factions|Traders-and-Factions]].
- Server owners can turn generation off or change how often it happens (see [[Configuration]]):
  - `enable_world_generation`, `enable_structure_generation`, `enable_town_generation`,
  - `random_generation_chance`, `town_generation_chance`, `town_min_distance`,
  - `spawn_protection_radius`: no random structures this close to the world spawn.
- Large structures are placed over several ticks, so the server doesn't freeze while one is built.
- Structures in snowy forests no longer stand on a pillar at tree-top height. Snow lying on leaves or logs is not taken as ground, and leaves of a mod count as leaves even when the mod left them out of the leaves tag. Snow on the ground still counts. Towns look for their ground the same way.
- A ground structure is not placed where the fill under it would be deeper than 8 blocks (`structure_max_underfill_depth`, 0 turns the limit off). Water counts from its surface, so shores and harbours are not refused for deep water. This limits world generation only.
- **Structures step into the terrain.** Above a ground structure the terrain is cleared as a slope, to 3 blocks over its top and one block higher per block outward, instead of a straight 50-block box. A site with more than 8 blocks of terrain above the structure is not used (`structure_max_overhead`, 0 brings back the old box).
- Ground structures get a smoothing border of at least 3 blocks, as wide as the height difference at their edge up to 8 (`structure_min_blend_border`). A template's own larger border wins.
- Around the structure the border and the slope keep the step between straight neighbours to 2 blocks, or the natural step there. Diagonal neighbours are not counted. Blocks next to water or lava are left standing. A new ground structure keeps at least 10 blocks from a town's area.
- **Room between structures.** A new single structure is not placed within 48 blocks of an existing structure, edge to edge in x and z (`structure_min_distance`, 0 to 256, 0 switches it off). Flat land such as deserts is less crowded. A refused site is an ordinary failed try. Towns, capitals and the buildings of a town are not held to it. An existing `ancientwarfare-structure.toml` gains the key with 48. Only new chunks are affected.
- On steep sites a wall of several blocks can still stand at a structure's edge, where the bank is too high to step down within the border. At a shore the cut can end in a straight edge.
- Blending is world generation only, in new chunks. Structures you build with the drafting station, the builders or `/awtown generate` are not blended, and towns and capitals are built as before.
- Since beta 3 about half as many single structures are attempted per chunk (`random_generation_chance` 0.04, was 0.075). A server or world that already has its `ancientwarfare-structure.toml` keeps the value written there.
- Flowing water and lava no longer wash away mob spawners, protection flags, decorative flags, fire pits, statues, altar candles, chairs, stools, gibbets and coin stacks of structures. Structures generated earlier do not get lost blocks back.

## Guaranteed capitals

New in 2.0.0-beta.3. Faction capitals no longer depend on a lucky town roll. The mod now plans them in new land.

- The overworld is divided into capital regions of 2048 x 2048 blocks. In each 3 x 3 block of regions (6144 x 6144 blocks) the mod plans one walled capital of each faction, Empire, Norska, Nogg, Sarkonid and Undead, where it finds fitting free land. A faction can end without a capital in a block of regions when no fitting free land is left.
- The spots come from the world seed. They are planned when the first new chunk of a block of regions is generated, and only where the capital's whole square is still ungenerated.
- A capital looks first in its faction's own biomes, then in similar ones, then on any land that is not ocean, river, beach, stony shore, mountain peak, mushroom fields or cave.
- A capital is built after land of its square first generates, once one of the two build slots is free and no player stands in its town area. It is built at the town's smallest size, with walls and buildings, and with its capital hall while `capital_halls_enabled` is on. It is claimed at its hall like any other capital, see [[Conquest]].
- Distances: two guaranteed capitals are at least 1440 blocks apart (`town_min_distance`). An ordinary town keeps at least 400 blocks from a guaranteed capital of its own faction (`capital_gap_same_faction`) and 800 blocks from one of another faction (`capital_gap_other_faction`), also when the town has no faction. Structures are not placed on the land kept for a capital.
- A walled capital of the faction that already stands in that block of regions when it is planned, made by town generation or by `/awtown generate`, counts for its faction.
- Only while town generation is on.

### Near a planned capital

- While you stand in a waiting capital's town area, its build waits. It starts once nobody is inside and one of the two build slots is free.
- If you place or break a block by hand anywhere in its square, or use a bucket that changes a block there, the capital moves to another spot. Your change stays as you left it.
- These are not noticed: explosions, pistons, flowing water and lava, tool actions such as stripping logs, making paths or tilling, changes by mobs, mod blocks that send no block event, and blocks that break at once or can be replaced, such as grass, flowers, snow layers, torches, redstone wire, slime blocks, scaffolding and TNT. A capital can be built over those.
- A build is refused when a chunk of its square was generated without it, or when the town's area check fails (no ground, deep water, a structure or town within 25 blocks). Each refusal uses one of 3 tries (`capital_region_build_tries`) and the capital moves to its next spot. With the tries used up, or when no fitting spot is left, the faction has no capital in that block of regions. Moves caused by a player use no try.

### In an existing world

- **The update switches guaranteed capitals on.** A capital is planned only where its whole square is new land, so capitals appear in land nobody has explored yet. In a well explored block of regions a faction can end without one.
- Old towns and structures are left as they are.
- A world keeps the region size it had when its first capital plan was made.
- Switching guaranteed capitals off and on again usually costs a waiting capital nothing, also when land of its square generated in between. One case costs a try: an ordinary structure that generated within 25 blocks of its town area while they were off makes its area check fail when they are on again. A block placed or broken by hand in its square while they are off still moves it to another spot, with no try.

### Switching it off

Set `capital_regions_enabled` to false in `ancientwarfare-structure.toml`, section `a_world-gen_settings`. No new capitals are then planned or built, and the land kept for them is free for other structures and towns. Capitals already built stay. All capital keys are in [[Configuration]].

## Building a structure in survival: the Drafting Station

The item is called **Drafting Bench**, and its screen is titled Drafting Station.


- **Recipe:** paper top middle, a crafting table in the centre, stone bottom middle, planks in the side columns.
- Its screen has three tabs:
  - **Draft:** pick a structure (only templates marked for survival are listed), put in the items it needs, and start it.
  - **Needs:** one cell per item, with the total still needed.
  - **Structures:** the list to choose from, with a search box.
- When it is done it gives you a **survival structure builder** block.
- **Stop** asks for a second click, because the items used so far are lost.
- Place the builder where the structure should go. **Craftsman NPCs** with a hammer work on it, or you can work on it with a hammer yourself. It first clears what is in its way, then builds.
- Blocks of a missing mod that take a stand-in are listed in the resources, shown in the preview and placed. The stand-ins are picked when you choose the template, so adding a mod halfway does not change them. A stand-in whose mod you remove is left out.
- Chest slots that would be filled from a loot table stay empty in a survival build, and you do not pay for them.

## Creative tools

- **Structure Builder** (item): pick any structure and place it at once, with a preview while you aim.
- The preview of the structure builders is tinted blue and see-through, so it is not taken for real buildings. Each player can change the tint with `preview_tint` in `ancientwarfare-structure-client.toml` (0.7, 0 for solid blocks). Banners and flags in the preview are not tinted.
- **WorldGen Structure Builder** and **Instant Town Building Tool**: place a structure or town the way world generation would.
- **Structure Scanner** (item and block): scan your own build into a template.
  - Press **Z** on two corners, then **Z** a third time to set the front and offset. Then right-click in the air (within 10 blocks of that third point) to open its settings: name, where it may generate (ground, underground, sky, water…), biomes, dimensions and needed mods.
  - Templates you scan are saved to `config/ancientwarfare/structures/export/`, or straight into `included/` when the scanner is set to include them.
- **Advanced spawners**, the **loot chest placer**, **sound blocks**, **gates** and decoration blocks (fire pits, totem poles, coffins, banners) for your builds.

## Gates

- Gates open with a right-click by the owner, their team or friends (anyone, if the gate has no owner), or by redstone at their bottom corners.
- Sneak + right-click opens the gate screen. Only a creative player can change a gate's owner.
- Packing a gate up asks for a second click.

## Structures from missing mods

Many templates were made for 1.12 mods that are gone or renamed. What happens to their blocks, creatures and items:

- **Renamed:** when the mod's current version is installed and only the name changed, the new name is used. For example Ice and Fire Community Edition, Pam's HarvestCraft 2 and Reliquary Reincarnations.
- **Blocks:** a missing block takes a stand-in, a similar block of another installed mod or else a vanilla one. There is one choice per structure, and one per town, so a town's houses, walls and lamps match. `content_mod_priority` decides which mod wins. The built-in stand-in lists hold no block of value: no enchanting tables, lodestones, respawn anchors, ores or spawners. A pack maker's own copy of `content_map.json` decides for its own rows.
- **Creatures:** a missing creature takes a stand-in of the same kind (hostile, peaceful or boss) and of similar strength, at most `content_size_margin` blocks larger. Where the kind, strength or size of a creature is not known, that check is skipped. Ghasts, giants, withers, ender dragons and wardens are never used. Mob spawners of missing creatures spawn the same stand-in.
- **Chests:** a slot whose item is missing is filled when the chest is placed, from one roll of a loot table per chest: the faction's own table, else the vanilla dungeon chest. As many missing slots are filled as the roll gives stacks, the rest stay empty. Your pack's loot changes join in, so things of value can be found. The same chest in the same world always gets the same loot. Slots with real items keep them. Switch this off with `content_loot_fill`.
- **Other items** (in creatures' hands and armour, in traders' trades, and in chests with their own loot settings) take a plain stand-in of the same kind, never anything of value. A spawn egg of a missing creature becomes the egg of its stand-in.
- **Templates made for a missing mod** (a `mods=` line) now load when every missing block, creature and item has a new name or a stand-in from another installed mod. A vanilla stand-in alone never lets one in.
- Switch all of this off with `content_mapping_enabled`. Then missing blocks, items and creatures are left out as before.
- Only new chunks are affected. Placed structures never change.

## Biome names in templates

- Each template lists the biomes it may generate in. A name that exists in your game is used exactly as written. Old 1.12 vanilla names, such as `minecraft:swampland`, are read as their current biomes.
- **By kind:** a name that does not exist (a biome of a 1.12 mod, or of a mod you don't have) is filled by kind: every biome of your game, from any mod, that carries the right biome tags. For example the old Biomes O' Plenty `dead_swamp` takes every biome tagged `c:is_swamp`. A name with no row, or whose kind matches nothing, is skipped.
- **Modded biomes of the same kind:** a template that lists vanilla biomes may also generate in modded biomes of the same kind (`structure_biomes_mod_fill`, on). Vanilla biomes are never added this way, so a game without biome mods is unchanged.
- **Tags:** a template may also name a biome tag directly, for example `biomeList=#c:is_swamp`.
- **Newer vanilla biomes:** meadows take the structures and towns of plains, cherry groves those of flower forests, and mangrove swamps those of swamps, the Undead graveyards included.
- **Biomes O' Plenty biomes that no template reached:** snowy coniferous forests, snowy fir clearings and snowy maple woods take those of snowy taiga, the Norska towns included. Coniferous forests, fir clearings and fields take those of taiga, tropics those of jungle, wasteland steppes those of wasteland, crags those of stony shores, and auroral gardens those of frozen oceans and frozen rivers.

### For pack makers: substitutions.json

- The kinds are in `registry/structure/substitutions.json`, section `biomes`. The built-in file has a row for each of the 51 old Biomes O' Plenty names. A row can have `ids` (exact biome ids, used when they exist) and three tag lists: `all` (every one), `any` (at least one) and `none` (not one).
- Section `biome_extras` gives a template biome name extra biome ids, for example `"minecraft:jungle": ["biomesoplenty:tropics"]`. Ids that are not in the game are skipped. These ids are added on their own and never bring in other modded biomes of their kind.
- Your own rows go into `config/ancientwarfare/registry/structure/substitutions.json`, with only the rows you want. They replace the built-in rows of the same name, and the other built-in rows stay. The file is read at start-up.
- To switch one built-in row off, give it an empty row in your copy, for example `"biomesoplenty:mangrove": {}`, or an empty list in `biome_extras`.
- A biome mod that does not tag its biomes can be helped with an ordinary datapack tag file, for example `data/c/tags/worldgen/biome/is_swamp.json` with `{"replace": false, "values": ["somemod:fen"]}`.
- Only new chunks are affected. Chunks that already exist are never changed.

## Commands for operators

- `/awtown list` names the town templates. `/awtown generate <town>` builds a whole town where you stand, or at `<x> <z>`, with the same generator as towns in a new world: walls, buildings, villagers and, for the five walled capitals, the capital hall. A capital made this way can be cleared and claimed at its hall like any other.
  - It ignores the biome, the dimension, the protected area around world spawn, other towns nearby and the town generation setting.
  - It refuses an unloaded place, a place without solid ground or over deep water, and an area where a structure or town stands or is within 25 blocks.
  - It also refuses an area over land kept for a guaranteed capital. It does not keep the 400 and 800 block distances to capitals.
- `/awcapital locate <faction>` names the nearest guaranteed capital of that faction in the block of regions you stand in and the eight around it: position, distance and whether it is built, planned, being moved to a new spot or an older capital. `/awcapital locate` without a faction lists all five for the block of regions you stand in, failed ones included. Chat calls a block of regions a super-region.
  - Example: "Empire capital at 824 5352, 5415 blocks, planned (not built yet)".
  - Where nothing is planned yet it says so: the plan is made when the first new chunk there is generated.
  - Operators, level 2, also from the server console, where it answers for the world spawn. It only reads the saved plans and loads no land. Overworld only: in another dimension it answers "Capital plans are for the overworld. Use this command there."
- `/awstructure missing` prints one line that counts the missing biome names, blocks, items and creatures. Add `biomes`, `blocks`, `items`, `entities` or `templates` for the list of that kind, with what each became or why it stayed out, and a name for one entry. One line at server start counts them.
- `/awstructure reload` loads the templates again. Players online then get only the new list of names.

## Your own 1.12 templates

- Put your `.aws` and `.awt` (town) templates into `config/ancientwarfare/structures/included/`. They are converted when they load. A template with the same name as a built-in one replaces it, and the log says so.
- Missing blocks, items, creatures and biomes are handled as described above.
- A town template with a bad value or a line with missing parts is left out with an error that names the file, the line and the reason. The other templates load.
- The mod reads your templates and does not change the files. Keep a copy of your originals anyway.
- The bundled pack loads by default (`load_default_structure_pack`).

---
Back to [[Home]]
