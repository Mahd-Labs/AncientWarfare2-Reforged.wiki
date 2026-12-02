# Configuration

## Where the files are

All files are in the game's `config/` folder. They are created with their defaults the first time the game starts, and most keys have a comment in the file that says what they do and their default.

In the game you can also open them: Game Menu → Mods → Ancient Warfare 2: Reforged → Config, with **Common Options** and, further down, **Client Options**.

| File | What it covers |
|---|---|
| `ancientwarfare-core.toml` | recipes, block-break events, worker energy |
| `ancientwarfare-automation.toml` | torque power, worksites, mailboxes |
| `ancientwarfare-npc.toml` | NPC levels and tiers, food, upkeep, combat, factions |
| `ancientwarfare-structure.toml` | world generation of structures and towns, gates, the template pack |
| `ancientwarfare-vehicle.toml` | siege weapons and their ammunition |
| `ancientwarfare-npc-client.toml` | your own computer: screens, NPC skins, name plates, the look-at panel, the command wheel |
| `ancientwarfare-vehicle-client.toml` | your own computer: siege weapon name plates and overlay |
| `ancientwarfare-epicfight-server.toml` | Epic Fight animations. Created only when Epic Fight is installed (a copy in a world's `serverconfig/` folder overrides it for that world) |

- The first five are read by the server and by every client from their own copy. Nothing is sent from the server. **Gameplay follows the server's copy.** Some sections say in their comments that client and server must match, so give players the same five files as the server.
- The two `-client` files matter only on each player's own computer and can differ.
- The mod reads a file again when it is saved while the game runs. Settings used once at start-up (such as `load_default_structure_pack`) need a restart. When in doubt, restart.
- Settings of the warehouse armoury, port, Network Link and town hall are kept in each block, on its screen, not in the config.

## New in 2.0

| File | Section | Key | Default | What it does |
|---|---|---|---|---|
| `ancientwarfare-npc.toml` | `tiers` | `promotion_offer_level` | 10 | level from which an NPC can be promoted, separate from the level caps |
| `ancientwarfare-npc.toml` | `tiers` | `tier_level_cap_factors` | [2, 3, 4] | level caps of tiers 2, 3 and 4 as multiples of the tier 1 caps |
| `ancientwarfare-npc.toml` | `tiers` | `tier_step_multiplier` | 1.25 | each tier above 1 multiplies max health, damage and work by this (compounding) |
| `ancientwarfare-npc.toml` | `improvements` | `medic_heal_scales` | true | medics heal more with level and reach farther with tier. Off: 0.5 a second, by touch only |
| `ancientwarfare-npc.toml` | `improvements` | `medic_stays_near` | true | a medic heals before it chases enemies, and stays near where it stood (needs a restart) |
| `ancientwarfare-npc.toml` | `improvements` | `npc_unsupplied_archer_delay` | 50 | ticks between an owned archer's free arrows when it has no real arrow, 1 to 200 (35 = the original rate) |
| `ancientwarfare-npc-client.toml` | | `glance_overlay` | true | the look-at panel for your NPCs and worksites |
| `ancientwarfare-npc-client.toml` | | `baton_pick_runs` | true | the command wheel's "On pick" switch: true = Apply and run, false = Apply |
| `ancientwarfare-npc-client.toml` | | `classic_screens` | false | true draws the new screens (the NPC screen, warehouse, armoury and the rest) in the classic light, vanilla-like look, keeping their new layout and tabs |
| `ancientwarfare-automation.toml` | Server Options | `fruit_farm_auto_detect_right_click` | true | the fruit farm also picks right-click fruit that is not in the tag |
| `ancientwarfare-epicfight-server.toml` (only with Epic Fight installed) | | `npc_combat_animations` | false | Epic Fight combat animations for NPCs that fight in melee. Created and read only when Epic Fight is installed |

- **Removed in 2.0:** `use_research_system` and `no_research_recipes` (no recipe needs research any more).
- `npc_worker_max_level` and `npc_combat_max_level` (10) are now the **tier 1** caps. Higher tiers multiply them by `tier_level_cap_factors`.
- **Block tags for pack makers:** `ancientwarfare:fruit_farm/right_click` (fruit the fruit farm picks with a right-click) and `ancientwarfare:fruit_farm/never_right_click` (never clicked, also when found automatically).

## New in 2.0.0-beta.2

**`ancientwarfare-npc.toml`**
- Section `population`: the population cap, conquest, town hall reach and `capital_bonus` (1: extra conquests for a capital). All keys with their defaults are on the [[Conquest]] page.
- Section `tiers`: `promotion_xp_levels` (5, 10, 0), `promotion_items_tier2` (none), `promotion_items_tier3` (for the eight classes their tool or weapon and 2 gold ingots, every other NPC 3 gold ingots), `promotion_pay_from` (`inventory_then_warehouse` or `inventory`): the cost of promotion. See [[NPCs]].
- Section `capital_recruits`: `capital_recruits_enabled` (true), the four profiles `recruit_profile_knight`, `recruit_profile_warband`, `recruit_profile_wizard`, `recruit_profile_sapper`, `recruit_costs` and `recruit_pay_from` (`inventory_then_warehouse` or `inventory`), and the ability keys: `recruit_abilities_enabled`, a switch and a cooldown for each ability, `sapper_charge_power`, `sapper_charge_breaks_blocks`, `sapper_charge_fire`. All keys with their defaults are on the [[Capital recruits|Capital-recruits]] page.
- Six `wizard_ars_*` keys in `capital_recruits`, used only with Ars Nouveau installed. See [[Capital recruits|Capital-recruits]].
- Section `npc_targets`: `extra_hostile_mobs` and `ignored_mobs` (both empty): mobs your NPCs also attack, and mobs no NPC targets on sight. Applies on save. See [[Capital recruits|Capital-recruits]], "What your NPCs fight".
- `medic_heal_scales` (true), section `improvements`: medics heal more with level and reach farther with tier. Off: 0.5 a second, by touch only. See [[NPCs]].
- Tags for pack makers: entity tag `ancientwarfare:challenge_immune` (mobs the Knight's Challenge never pulls) and block tag `ancientwarfare:satchel_spares` (blocks the satchel never breaks). Both are empty.
- **Registry override folder:** a file at `config/ancientwarfare/registry/<path>.json` replaces the built-in registry file of the same path, for example `npc/target_lists.json` for the lists of mobs NPCs attack. It replaces the whole file, is read once at start-up and needs a restart. `/reload` does not reach it.

**`ancientwarfare-structure.toml`**, section `a_world-gen_settings`
- `capital_halls_enabled` (true): walled faction towns get a capital hall. Off: no new hall is placed, and halls already standing stay.

**`ancientwarfare-core.toml`**
- `servercore_full_ticks` (true): only matters with ServerCore installed. On: NPCs, siege vehicles and their missiles carry ServerCore's `exclude_ear` tag, so its activation range does not slow them. Off: the tag is taken off when they are next loaded. See [[Compatibility]].

**Client** (`ancientwarfare-npc-client.toml`)
- `render_town_bounds` (false): town borders on or off. The same switch as the map tile on the town hall screen and the "Show town borders" key.

## Improvements over the original, and how to switch them off

Where this port behaves differently from Ancient Warfare 2 for 1.12, a switch restores the original. The keys are in the section `[improvements]`, except the three `town_search_*` keys, which are in `[a_world-gen_settings]`.

**`ancientwarfare-npc.toml`**

| Key | Default | Original | What it does |
|---|---|---|---|
| `reuse_paths` | true | false | an NPC keeps its path while it still leads to the same place, and waits 1, 2, then 4 s before searching again for a place it couldn't reach |
| `skip_unreachable_worksites` | true | false | a worker that gets no closer to a worksite it chose itself for 10 seconds skips it for 30 s (then 1, then 2 minutes) and looks for another. A worksite you assigned is never skipped |
| `medic_heals_worst_first` | true | false | medics treat the most injured NPC first |
| `upkeep_counts_only_taken_food` | true | false | one food item taken from a town hall no longer fills the whole food bar |
| `npc_level_editor` | true | false | the NPC's screen shows its level, and the creative controls show and edit level and experience |

**`ancientwarfare-vehicle.toml`**

| Key | Default | Original | What it does |
|---|---|---|---|
| `ammo_fallback` | true | false | a siege weapon uses other loaded ammunition when the chosen type runs out |
| `missile_hit_margin` | 0.5 | 0.3 | how far (blocks) a missile may pass outside a target and still hit it |
| `missile_hit_sweep` | true | false | missiles test every entity along their whole step per tick |
| `crew_leads_targets` | true | false | NPC crews aim ahead of moving targets |
| `crew_accuracy_per_level` | 0.067 | 0 | each crew level removes this share of the scatter |
| `crew_accuracy_max_reduction` | 0.5 | - | the most scatter levels can remove |

**`ancientwarfare-structure.toml`**

| Key | Default | Original | What it does |
|---|---|---|---|
| `budgeted_placement` | true | false | large structures are placed over several ticks instead of in one |
| `placement_ms_per_tick` | 10 | - | time per tick for that |
| `background_attempt_chunks` | true | false | world-generation attempts wait for their terrain instead of generating it on the server thread |
| `town_search_height_drop` | 12 | 3 | how many blocks a chunk may lie below the town search start and still join the town area |
| `town_search_water_fraction` | 0.25 | 0 | share of a chunk that may be deep water |
| `town_search_rough_fraction` | 0.25 | 0 | share of a town's chunks that may be too low, too high or under water (levelled or filled when built) |

## Settings players often change

**`ancientwarfare-structure.toml`**:
- `enable_world_generation` (section `[02_server_settings]`), `enable_structure_generation`, `enable_town_generation` (section `[a_world-gen_settings]`): turn all world generation, single structures or towns off.

The next keys are in `[a_world-gen_settings]`:
- `random_generation_chance` (0.075): chance per chunk that a structure is attempted.
- `town_generation_chance` (0.125) and `town_min_distance` (1440): chance per chunk that a town is attempted, and the least distance between towns.
- `spawn_protection_radius` (400): no random structures this close to the world spawn.
- `load_default_structure_pack` (true): load the bundled templates.

**`ancientwarfare-npc.toml`**:
- `npc_worker_max_level`, `npc_combat_max_level` (10): the tier 1 level caps.
- `town_hall_max_range` (100): the starting reach of town halls, and the range new halls start with. Conquests raise the reach up to `town_reach_max` (300). See [[Conquest]].
- `archer_attack_range` (60.0): attack range of archers. Mounted archers use half.
- `allow_upkeep_any_inventory` (true): false allows only town halls as upkeep places.
- `npc_vanilla_equipment_drop_rate` (true): false makes faction NPCs always drop all their equipment.
- `npc_repack_creative_only` (false): true allows repacking NPCs only in creative mode.
- `starting_faction_standings`: other starting standings with factions, as "faction=standing". Only for factions whose standing can change (the friendly ones).

**`ancientwarfare-vehicle.toml`**:
- `shots_destroys_blocks` (true), `block_fires` (true): whether siege shots break blocks and start fires.
- `allow_friendly_fire` (false): whether shots can hurt friendly NPCs and players.
- `owned_soldiers_use_ammo` (true): whether your NPC crews need ammunition.

**`ancientwarfare-core.toml`**:
- `disabled_recipes` (empty): item ids whose Ancient Warfare recipe is disabled.

**Client** (`ancientwarfare-npc-client.toml`, `ancientwarfare-vehicle-client.toml`):
- `render_friendly_nameplates`, `render_hostile_nameplates` (false): name plates above NPCs.
- `render_vehicle_nameplates` (true), `render_overlay` (true): siege weapon name plates and the riding overlay.
- `load_default_skin_pack` (true): the bundled NPC skins.

## Key bindings

In Controls, under "Ancient Warfare 2: Reforged" (Show work area outlines is under "Ancient Warfare 2: Reforged - Automation", the siege weapon keys under "Ancient Warfare 2: Reforged - Vehicles"):

| Name | Default |
|---|---|
| Command wheel (with the baton) | H |
| Look-at panel on/off | not bound |
| Alt. Item Function 1 to 5 (orders, baton, scanner…) | Z, X, C, V, B |
| Show work area outlines | F8 |
| Siege weapon keys | see [[Siege Weapons|Siege-Weapons]] |

## Commands (operators)

The main ones (others exist: `/awresearch`, `/awutils`, `/awstructure`, `/awwarehouse`, `/awnpcdebug`, `/awteams`):


- `/awfaction get <player>`: shows a player's faction standings.
- `/awnpctier`: read or set an NPC's tier, for testing. It keeps the NPC's level and banks none. A lower tier brings the level down to that tier's cap.

---
Back to [[Home]]
