# Compatibility

Ancient Warfare 2: Reforged needs only Minecraft 1.21.1 and NeoForge 21.1.122 or newer. On an older NeoForge the loader says a newer one is needed. Every mod below is optional.

## Teams: vanilla scoreboard teams

- Players on the same vanilla scoreboard team count as teammates. They can open and command each other's NPCs and blocks, except a private mailbox, which opens only for its owner and operators.
- Set them up with the vanilla `/team` commands.

## FTB Teams

- Members of the same FTB Teams party count as teammates. They don't attack each other's NPCs, can command them, and can use each other's armoury and port.
- Two parties that have both added each other as allies are friends: their NPCs leave each other alone.
- Party members open each other's claimed chests, and a conquest by one counts for the party. An ally opens the other's chests. Leaving or joining a party takes effect at once. Party chests, party credit and claims hold after a restart. Find works for a party member.
- Allies don't share conquest credit. Only the party does.
- An ally can open your town hall and capital hall. Allies get no Find and see none of your NPCs in your town hall.
- If something about parties or allies doesn't work as described, please report it: https://github.com/Mahd-Labs/AncientWarfare2-Reforged/issues

## Applied Energistics 2 and Refined Storage 2

- Put a storage bus (AE2) or an external storage (Refined Storage 2) on a **Warehouse Network Link**. Your terminal or grid then shows the warehouse's stock with true counts.
- Use one link per network, and don't also export from that network back into the same warehouse.
- See [[Warehouse Port and Network Link|Warehouse-Port-and-Network-Link]].

## Pipes and hoppers (any mod)

- The **Warehouse Port** lets pipes and hoppers move items in and out of the warehouse. Pipes see 54 slots: one stack of each kind, and up to 9 slots for a kind that doesn't stack (one item each).
- Worksites expose their slots to hoppers and pipes through their **Sides** tab. They don't push items out by themselves.

## Epic Fight

- With Epic Fight installed, NPCs that fight in melee (your soldiers, commanders and medics, and faction soldiers and leaders) can use Epic Fight's combat animations. Archers, mounted NPCs and non-combat NPCs are not changed.
- It is **off by default**. Turn on `npc_combat_animations` in `config/ancientwarfare-epicfight-server.toml` (or in a per-world copy in the world's `serverconfig/` folder).
- Epic Fight is not bundled, and nothing changes without it.

## Ars Nouveau and Ars Elemental

- With Ars Nouveau installed, the Wizard recruit casts Ars spells instead of throwing Hex, with no mana. Only 18 Ars Nouveau glyphs are allowed.
- With the add-on Ars Elemental installed as well, its Spark and Envenom glyphs are allowed too. Its other glyphs stay refused.
- Neither mod is needed, and nothing changes without them. See [[Capital recruits|Capital-recruits]], "The Wizard with Ars Nouveau".

## JEI

- With JEI installed, the mod's recipes show in JEI, including those of the Engineering Bench, auto crafting and the warehouse crafting table, with the "+" recipe transfer into them.

## Jade, WTHIT and similar

- There is no Jade or WTHIT plugin. The mod has its own [[look-at panel|Commanding-NPCs]] for your NPCs and worksites.

## Farm mods

- Farms recognise other mods' crops, seeds and saplings through their tags (`minecraft:crops`, `minecraft:saplings`, `c:seeds`, `minecraft:villager_plantable_seeds`).
- **Fruit picked by right-click** (for example Pam's HarvestCraft 2 trees, Mama's Herbs and Harvest fruit leaves, Farmer's Delight tomatoes) is picked by the fruit farm.
  - Fruit that nobody listed is found automatically: any bone-mealable block with a whole-number "age" at its maximum. Server owners can switch that off (`fruit_farm_auto_detect_right_click`).
  - Pack makers can add blocks with the block tag `ancientwarfare:fruit_farm/right_click`, and exclude them with `ancientwarfare:fruit_farm/never_right_click`.
- **Farmer's Delight:** the crop farm harvests tomato vines by breaking and replanting them (a fruit farm picks them and keeps the vine), and plants and harvests rice in water. Rice and its panicle (the top part) are harvested as one plant: the panicle's drops go into the farm, with the farm's fortune, instead of falling beside the plot.

## When another mod's code fails

- Another mod's crop, block, animal or loot can't crash a worksite or an NPC. The worksite skips it for a while and its status line says "skipping <name>". See [[Worksites|Worksites]].
- The same protection covers siege shots that break blocks, mod beds without the vanilla bed properties, and mod food with unusual food code.
- The server log gets one line per kind, worded for that mod's bug tracker.

## Land claims and protection mods

- When a claim refuses a worksite's block change, the worksite says "blocked, maybe a land claim". Claim the area for the worksite's owner, or move the work area.

## Other mods with fixes

- **Sodium and Iris:** the client crash near joined torque shafts is fixed for Sodium 0.8.13 and 0.8.15, also with Sodium, Iris and Entity Culling together.
- **LambDynamicLights:** a client crash is fixed. Faction NPC ids now use underscores instead of dots. The 1.0 ids with dots (for example `ancientwarfare:faction.soldier.elite`) still work in worlds, spawners, configs and commands such as `/summon`. The 1.12 `ancientwarfarenpc:` ids are refused in commands.
- **Inventory Profiles Next:** its sort key and buttons no longer move your items into an NPC's equipment or a worksite's slots. On this mod's screens it sorts only your own inventory, and its buttons sit beside the window.
  - This works through a hints file the mod writes into Inventory Profiles Next's config folder (`integrationHints/ancientwarfare.json`). If you edit that file, it is left as it is.
- **Mods that boost mob health** (for example by +150 %) no longer make your NPCs' max health grow with every restart.
- **Skin packs** can contain slim (Alex-style) skins.

## Known interactions

### ServerCore

ServerCore's activation range lets an entity with no player within 16 blocks tick only once a second. NPCs, siege vehicles and their missiles would then walk, work, aim and fly 20 times slower out of sight.
- From 2.0.0-beta.2 on they opt out by themselves: each carries ServerCore's own `exclude_ear` tag when it is created or loaded, also in existing worlds. The core setting `servercore_full_ticks` (on by default) switches this off.
- On older versions (1.0.x, 2.0.0-beta.1), add our entity ids by hand under `activation-range: excluded-entity-types:` in `config/servercore/config.yml`: the NPC types (`ancientwarfare:aw_npc_worker`, `aw_npc_combat`, `aw_npc_courier`, `aw_npc_trader`, `aw_npc_priest`, `aw_npc_bard`, `aw_npc_siege_engineer` and the `faction_*` types), `ancientwarfare:vehicle` and `ancientwarfare:missile`.
- **Use only ids your installed version has.** One unknown id makes ServerCore ignore its whole config file and run on its defaults. `ancientwarfare:satchel_charge` exists only from 2.0.0-beta.2 on.
- After changing the list, restart the server (or reload the chunks): entities already loaded keep their old state.

## Resource packs

- Every screen of the mod can be restyled. Its textures are GUI sprites under `assets/ancientwarfare/textures/gui/sprites/`, with nine-slice scaling.
- Buttons, checkboxes, text fields and slots use vanilla's own sprites, so the High Contrast pack and dark GUI packs change them too.
- Changing resource packs while the game runs, or any reload such as F3+T, now works with the mod installed. In 1.0.x and beta 2 the reload failed and the selected packs were dropped.

---
Back to [[Home]]
