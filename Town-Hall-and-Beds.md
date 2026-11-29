# Town Hall and Beds

The town hall feeds and houses the NPCs in its reach, and it records the deaths of its NPCs so a priest can raise them.

- **Recipe:** stone bricks in the four corners, a chest in the centre, logs left and right of it and below it; the top middle stays empty.

## The Hall tab

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/town_hall_after.png" width="420" alt="Town hall">

- **Name:** a name for this town hall.
- **Range:** NPCs within this many blocks eat and sleep here. It starts at 100.
  - Steps: ± 1, shift ± 8, ctrl to 1 or the maximum.
  - The server's `town_hall_max_range` (100 by default) is the most it allows, and the screen says so.
- **Food stock:** food for the NPCs that eat here. Rotten flesh doesn't count.
- Changes are saved when the screen closes.

## The Deaths tab

- Lists this town's NPCs that died: who, of what ("Shot", "Blown up", "Drowned", "Starved"…), where, and whether they were raised.
- A row shows **Dead**, **Raising** (a priest is at work) or **Raised**.
- A priest of this town can raise a dead NPC.
- **Clear list** removes every entry, after which none of them can be raised. It asks for a second click.

## Homes

Each NPC has a home. It goes home at night and when in danger.

- **A new worker, courier or other non-soldier** treats its town hall as home.
- **A soldier** keeps the spot where you placed it.
- **A home you set yourself** is never changed. Use **Set home** on the NPC's screen (its home becomes where it stands) or the baton's **Set home** mode.
  - The ✘ next to Set home sends it back to its default home: the town hall if it has one, otherwise where it stands. The baton's Clear home mode does the same.
- **The first town hall** an NPC belongs to stays its home while that hall's range still reaches it.
- NPCs from a 1.0.x world keep the homes they had.
- The look-at panel shows the home: "Home: town hall", "Home: set by you" or "Home: where it was placed".

## Beds

- An NPC whose home is its town hall sleeps in the **free bed nearest the hall**, within 48 blocks of it (or the hall's range, if smaller). With no free bed it sleeps near its home and looks again later.
- When it finds no bed it can reach, it waits ("Waiting: no bed it can reach") and looks again after 1 minute, then after 2. Placing a bed, or giving it a new home, ends the wait.
- Beds from other mods work when they have the vanilla bed properties. A mod bed that fails in its own code is skipped instead of crashing the game.

## Night, rain and danger

- Workers on a day shift work by day and sleep at night; a night shift does the opposite (set in the work order).
- In rain, workers with a roof over their heads keep working. Others look for cover near their work before going home.
- Couriers ignore rain.
- Couriers and other non-fighters run from danger:
  - They run home, or to their town hall when the danger is at their home or they have none.
  - If a monster stands in the way, they wait at a distance.
  - They remember a threat they have seen for a while, even after losing sight of it, and do not go back to a place it stands near.
  - They can't outrun a monster that chases them. **Guards and walls are what keep workers alive.**

## Food

- NPCs in a town hall's range eat from its food stock.
- An upkeep order sends an NPC to another chest for its food instead. See [[Commanding NPCs|Commanding-NPCs]].
- One food item taken from the town hall no longer fills the whole food bar, as it did in the original (`upkeep_counts_only_taken_food`).

---
Back to [[Home]]
