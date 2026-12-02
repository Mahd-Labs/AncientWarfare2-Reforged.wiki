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

## Creative tools

- **Structure Builder** (item): pick any structure and place it at once, with a preview while you aim.
- **WorldGen Structure Builder** and **Instant Town Building Tool**: place a structure or town the way world generation would.
- **Structure Scanner** (item and block): scan your own build into a template.
  - Press **Z** on two corners, then **Z** a third time to set the front and offset. Then right-click in the air (within 10 blocks of that third point) to open its settings: name, where it may generate (ground, underground, sky, water…), biomes, dimensions and needed mods.
  - Templates you scan are saved to `config/ancientwarfare/structures/export/`, or straight into `included/` when the scanner is set to include them.
- **Advanced spawners**, the **loot chest placer**, **sound blocks**, **gates** and decoration blocks (fire pits, totem poles, coffins, banners) for your builds.

## Gates

- Gates open with a right-click by the owner, their team or friends (anyone, if the gate has no owner), or by redstone at their bottom corners.
- Sneak + right-click opens the gate screen. Only a creative player can change a gate's owner.
- Packing a gate up asks for a second click.

## Your own 1.12 templates

- Put your `.aws` and `.awt` (town) templates into `config/ancientwarfare/structures/included/`. They are converted when they load.
- Blocks and items of mods that are not installed are skipped. Templates that need such mods are left out, and the log says how many.
- **A template in that folder that needed fixes is rewritten in place,** as in the original. Keep a copy of your originals.
- The bundled pack loads by default (`load_default_structure_pack`).

---
Back to [[Home]]
