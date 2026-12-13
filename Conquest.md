# Conquest

Conquering the structures that generate in the world lets you keep more NPCs, and lets your town halls reach further. This page explains how it works and what you can change in the config.

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/conquest_hall_tab.png" width="420" alt="Town hall screen with the conquests and the NPC count against the cap">

## The population cap

- Each player may own a limited number of NPCs: **50** at the start.
- At the cap, placing a new NPC from a spawner item is refused, and you keep the item. The action bar says "Population cap 50 / 50: conquer to raise it."
- **Nothing is ever removed.** NPCs you already have stay, even above the cap.
- Creative players are never refused, but their NPCs still count.
- The town hall's Hall tab shows your conquests and your NPCs against the cap, for example "Conquests: 4 · NPCs 51 / 250". A teammate who opens your hall sees the hall owner's numbers.
- **Old worlds:** your NPC count fills in as the areas your NPCs are in get loaded.

## Conquering a structure

- A conquest is claiming the **protection flag** of a generated structure: clear its enemies and spawners, then right-click the flag.
- Each conquest adds **50** to your cap, up to **1000**.
- Bigger structures count more:

| Structure value | Counts as |
|---|---|
| below 50 | nothing ("Too small to count as a conquest.") |
| 50 to 99 | 1 conquest |
| 100 to 199 | 2 conquests |
| 200 and up | 3 conquests |

- A structure counts **once**: for whoever claims it first, and their team. Claiming another flag of the same structure later gives no credit. Someone else who claims it afterwards is told "Already conquered by someone else: it doesn't count again."
- A claim is refused, with a line on the action bar, while part of the structure is in a chunk that is not loaded ("Can't conquer yet: part of this structure is not loaded. Stand nearer its middle and try again.") and when the flag is not in a structure ("This flag is not in a structure. There is nothing to conquer here.").
- The action bar names the structure in plain words, for example "You have conquered Empire Small Colony".
- The chat line after a claim gives your new cap, what it added and your conquests, for example "Population cap 200 (+150) · 3 conquests · counts 3".
- In a structure you claimed, natural hostile mobs may spawn again, also after a restart.

## Teams

- A conquest counts for **every member of the claimer's team**, online or not. Vanilla scoreboard teams and FTB Teams parties both count.
- Allies don't share: an FTB Teams ally is a friend, not a team member.
- The claimer is told how many team members were credited. Members who were offline hear "While you were away, your team conquered … structures." when they next log in.
- Someone who joins a team later doesn't get the team's earlier conquests. Someone who leaves keeps the conquests they were credited with.

## Finding structures: the Scout tab

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/conquest_scout_tab.png" width="420" alt="Town hall Scout tab listing unclaimed structures">

- The town hall's **Scout** tab lists up to **8 unclaimed structures within 1,000 blocks** of the hall, nearest first.
- Each row gives the structure's name, its direction (N, NE, E and so on), its distance in blocks (rounded to 10) and what it counts as a conquest.
- Only structures that have already generated, have a protection flag and are not claimed yet are listed. The list can be up to 30 seconds old.
- **Placing a town hall inside a structure you or your team conquered** tells you on the action bar whether the hall's range covers the structure.

## Town hall reach

- A town hall's range can be set up to **100 blocks, plus 10 per conquest** of the hall's owner, up to **300**.
- New town halls still start at 100.
- A hall that is already set higher than its owner's reach keeps its range, but it can only be lowered.
- The help line on the range stepper says where you stand: "Reach 140: each conquest adds 10.", "Reach 300: the highest there is." or "Above the reach (140): only lower."

## Town hall borders

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/conquest_borders.png" width="420" alt="Green border box of a town hall's range in the world">

- The **map tile** to the right of the name on the town hall screen switches borders on or off. There is also a key, "Show town borders", unbound by default (set it in Controls).
- With borders on, the range of every town hall **you may command** (yours and your team's) within 200 blocks is drawn as a green box.
- It is your own switch: off by default, and kept between sessions. Nobody is shown anyone else's town halls. Capital halls are shown to everyone (see [Capital halls](#capital-halls)).
- At a very low render distance (4 chunks), seen from outside, the far half of a large box may not be drawn. At render distance 12 the whole box is drawn.

## Commands (operators)

All need operator level 2.

| Command | What it does |
|---|---|
| `/awconquest get <player>` | shows the player's conquests, NPC count and cap, and the titles of capitals they hold |
| `/awconquest set <player> <n>` | sets the player's conquests to n |
| `/awconquest add <player> <n>` | adds n conquests (negative n takes them away) |
| `/awconquest recount <player>` | counts the player's NPCs again from the loaded areas. Others are added when their chunks load |
| `/awcapital locate [faction]` | where the guaranteed capitals are planned or built, see [[Structures and the Drafting Station|Structures-and-Drafting-Station]] |
| `/awcapital place` | sets the capital hall on the block you look at (within 20 blocks), for the capital town there. A town that already has a hall gets it moved, and the claim stays. |

## Worlds without structure generation

- Conquest is available only when structures or towns generate (`enable_world_generation` on, and `enable_structure_generation` or `enable_town_generation` on), and `conquest_enabled` is true.
- Otherwise the population cap is fixed at **1000** (`no_conquest_npc_cap`), and the town hall reach is **100** (`no_conquest_reach`, or `town_hall_max_range` if that is higher).
- The Hall tab then reads "No conquests · NPCs … / 1000", and the Scout tab says "Conquest is off in this world."

## Config

All in `ancientwarfare-npc.toml`, section `population`, except `town_hall_max_range` (section `02_server_settings`, same file).

| Key | Default | What it does |
|---|---|---|
| `conquest_enabled` | true | conquest raises the population cap and the town hall reach |
| `town_npc_cap_base` | 50 | population cap without conquests |
| `conquest_npc_per_claim` | 50 | cap added per conquest (0: conquest doesn't raise the cap) |
| `town_npc_cap_max` | 1000 | highest cap by conquest |
| `no_conquest_npc_cap` | 1000 | the cap when conquest is off or nothing generates |
| `conquest_value_steps` | 50, 100, 200 | structure values at which a conquest counts 1, 2, 3 |
| `conquest_value_worth` | 1, 2, 3 | conquests per value step |
| `conquest_reach_per_claim` | 10 | town hall reach added per conquest (0: conquest doesn't raise it) |
| `town_reach_max` | 300 | highest reach by conquest (if `town_hall_max_range` is higher, that is the reach) |
| `no_conquest_reach` | 100 | the reach when conquest is off or nothing generates |
| `town_hall_max_range` | 100 | the starting reach, and the range new town halls start with (section `02_server_settings`) |
| `scout_report_radius` | 1000 | how far the Scout tab looks, 16 to 4000 blocks |
| `population_check_minutes` | 10 | real minutes between population count checks |
| `population_forget_days` | 0 (never) | days after which an NPC that hasn't been seen stops counting |
| `capital_bonus` | 1 | extra conquests for claiming a capital, once per capital (0 to 10) |

In `ancientwarfare-structure.toml`, section `a_world-gen_settings`:

| Key | Default | What it does |
|---|---|---|
| `capital_halls_enabled` | true | walled faction towns get a capital hall. Off: no new hall is placed, and halls already standing stay. |
| `capital_regions_enabled` | true | guaranteed capitals, see below. Off: no new ones are planned or built, and capitals already built stay. |

Who owns how many NPCs and who conquered what is saved in the world's data file `AWPopulationData`.

## Capital halls

The walled towns of the five factions are their **capitals**: the Empire Walled City, the Norska Walled Town, the Nogg Walled Town, the Sarkonid Walled Town and the Undead Walled Graveyard. Each one has a **capital hall**, a town hall for the whole town.

### Guaranteed capitals
- Since beta 3 the mod plans one walled capital of each faction in each 3 x 3 block of capital regions of 2048 blocks, where it finds fitting free land. They are built in land that generates new.
- Two guaranteed capitals are at least 1440 blocks apart. Ordinary towns keep 400 blocks from a capital of their own faction and 800 from one of another faction.
- Standing in a planned capital's town area makes its build wait. Placing or breaking a block by hand in its square moves it to another spot. Grass, flowers, torches and other blocks that break at once or can be replaced do not count.
- In an existing world they appear in land nobody has explored yet.
- Operators find them with `/awcapital locate`. All details are in [[Structures and the Drafting Station|Structures-and-Drafting-Station]].

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/conquest_capital_view.png" width="420" alt="Capital screen of an unclaimed capital hall with the Claim button">

### Where the hall stands
- A capital hall is placed when the town generates, **beside the town's leader** (the spawner of the faction leader in the leader's building). If there is no free spot there, it goes to a fixed spot in that building or near it, else beside the door of the town's unique building, else at the town centre.
- The hall can't be broken in survival, isn't moved by pistons, survives explosions and has no item.
- "Inside the town" means the town's whole footprint at any height: catacombs below the town and towers above it count.

### Claiming a capital
- Open the hall and press **Claim**. The whole town is checked: every hostile faction NPC must be defeated and every hostile spawner destroyed or cleared, underground too.
- If the town is not clear, the screen says what is left: "Not clear: the leader lives.", "Not clear: 3 enemies left." or "Not clear: a spawner is left." The leader (else the nearest enemy) glows for 10 seconds, and a spawner is marked for 10 seconds.
- The whole town must be loaded. If not: "Not all loaded: go nearer the middle."
- Presses closer than 2 seconds apart are turned away ("Wait a moment, then try again.").
- A capital can be claimed **once**. After that it says "This capital belongs to …" to everyone outside the claimer's side.
- What a claim gives:
  - the town's own conquest (once per town, like any structure), plus **1 more** for the capital (`capital_bonus`). The hall's screen shows what a claim is worth now ("Worth … conquests"),
  - for the claimer and their team, as with any conquest,
  - a title in chat, for example "Your title: Bane of the Empire",
  - the hall becomes your town hall. Its area is the whole town (no range to set), and it serves you and your team. Everyone else sees a read-only Capital screen.
- **Creative players** see "Claim (creative)", which claims without the check. If the town was not clear, the conquests count for that player only, not their team.
- A claimed capital of the Empire, Norska, Nogg or Sarkonid also trains a **recruit** for its holder's team. See [[Capital recruits|Capital-recruits]].

### Town halls and flags inside a capital
- While a capital is **unclaimed**, nobody in survival can place a town hall in it or claim its protection flags: "Claim this capital at its capital hall first."
- Once it is claimed, the claimer's side can place town halls and claim the town's flags (this gives no extra conquest). Others are told "This capital belongs to …".
- Chests and digging in a capital with its hall are open to the hall holder and everyone friendly with them, without claiming each flag. Anyone else needs every flag of the town. For them chests stay locked and blocks are very slow to dig, from 3 blocks below the town's ground to 37 above it. A click on a locked chest there says "Claim this town at its capital hall to open this." or "This capital belongs to …".
- A smaller structure that lies inside a capital's footprint keeps its own flag and its own conquest.
- Creative players can still place town halls inside a capital.

### Borders
- With town borders on, every capital hall near you shows the town's outline to **everyone**: gold for an unclaimed capital or one your side holds, red for a capital someone else holds.

### Worlds from 1.0.x and beta 1
- A walled town generated before capital halls existed gets its hall the first time a player walks into it, at the town centre.
- A flag claimed in 1.0.x or beta 1 does not count for the hall: those versions did not save the town as conquered. Claim the hall too. A town you already cleared usually only needs the claim.
- If the town was conquered in beta 2 or later before its hall appeared, its hall comes **already claimed** for the player who conquered it (the earliest holder of the town's conquest, else the owner of the town's main flag). This adds no conquest. If that player can't be found yet, the hall waits.
- Until its hall appears, an old walled town keeps the old rules for town halls and flags.
- Operators can place or move a town's hall with `/awcapital place` (see Commands).

---
See also [[Town Hall and Beds|Town-Hall-and-Beds]], [[Living in a conquered structure|Living-in-a-conquered-structure]] and [[Configuration]]. Back to [[Home]]
