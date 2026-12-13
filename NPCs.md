# NPCs

Your NPCs work, fight, carry and trade for you. Each one belongs to the player who placed it. That player, and anyone who may command it (for example a teammate, see [[Compatibility]]), can open its screen and give it orders.

## Classes and how they are crafted

Every NPC is made from a spawner item. The recipe uses gold ingots, a [[food bundle|Getting-Started]] and one item that names the class. **The class item is used up and the NPC arrives empty-handed:** give it its weapon or tool, or let a [[Warehouse Armoury|Warehouse-Armoury]] do it.

**Fighters** (2 gold: gold in the left column, food bundle top right, class item bottom right):

| Class | Class item | Its hand takes | What it does |
|---|---|---|---|
| Soldier | wooden sword | melee weapons | fights in close combat |
| Archer | arrow | bows | shoots. See [Archers and arrows](#archers-and-arrows) |
| Medic | glass bottle | axes | heals hurt allies near it, and fights |
| Commander | wooden command baton | command batons | every 2 seconds gives a short (1 second) Strength boost to the NPCs around it that its owner may command, except other commanders |

**Workers** (1 gold: gold top left, food bundle top right, class item bottom right):

| Class | Class item | Its hand takes | Works at |
|---|---|---|---|
| Farmer | wooden hoe | hoes | crop, fruit, animal and fish farms |
| Lumberjack | wooden axe | axes | tree farm |
| Miner | wooden pickaxe | pickaxes | quarry |
| Craftsman | wooden hammer | hammers | auto crafting, the warehouse, the structure builder, the hand-cranked generator |

**Others** (2 gold. Courier, priest and bard: gold in the left column, food bundle top right, item bottom right):

| NPC | Item | What it does |
|---|---|---|
| Courier | white wool | carries items between places with a routing order (see [[Commanding NPCs|Commanding-NPCs]]) |
| Trader | gold in the left column, food bundle top middle, white wool bottom middle, a book bottom right | travels and trades with a trade order |
| Priest | book | raises NPCs of its town that died (see [[Town Hall and Beds|Town-Hall-and-Beds]]) |
| Bard | lute (a bard instrument) | plays tunes |

- **A class is fixed.** An archer's hand takes only bows, a farmer's only hoes. Hover the hand slot in its screen to see what it takes.
- **To place an NPC:** hold the spawner and right-click a block.

## The NPC's screen

Right-click your NPC to open its screen.

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/npc_inventory_after.png" width="420" alt="NPC screen">

- **Top:** its name (type to change it), its type and a **Skin** button.
- **Your own skins:** put png files into `config/ancientwarfare/npc/skins` (sub folders work too). Pick them as custom skins with the **Skin** button, or name them for an NPC type in a `skin_pack.meta` file in that folder, one line each, for example `worker=my_worker.png`. Each player needs the same files, because the server does not send them. A file that can't be read is left out, and the log names it.
- **Middle, next to the slots:** level, tier, experience and the **Promote** button.
- **Right:** **Follow**, **Set home**, **Pointer** (workers), **Repack** (turns the NPC back into an item), and the **Armoury** switch.
  - Traders have **Trades**, bards have **Tunes**, and in creative mode there is a **Creative** button.
- **Creative players and other players' NPCs:** in creative mode you can open any other player's NPC screen with a click, and promote that NPC for free. The other controls there are greyed and do nothing for you: no orders, no gear, no other screens of that NPC.
- **Slots:** main hand, off hand, armour, and two order slots below the hands. The upper one takes the upkeep order. The lower one takes the work, combat or routing order.
- **Status line at the bottom:** health, home, and what it needs (for example "Needs a tool"). Hover anything for what it does.

## Levels and experience

- NPCs gain experience by working, trading, fighting, killing and moving items.
- Each level adds 5 % to a worker's effectiveness and to a fighter's own base damage (the weapon's damage is added on top).
- The level cap at tier 1 is 10, for workers and fighters alike. Server owners can change it (`npc_worker_max_level`, `npc_combat_max_level`).
- Posting soldiers near a mob spawner trains them. This is intended.

## Tiers and promotion

NPCs start at **tier 1**.

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/npc_promote_after.png" width="420" alt="NPC screen with the Promote button">

- From **level 10**, the NPC's owner can press **Promote** to take it to tier 2, and later to tier 3. The button is always shown, and its help line says what is still missing ("reach level 10 first", "only the owner can promote", "tier 3 is the highest by promotion").
- **The levels it earned are kept as a bonus.** Its level starts again at 0 with a higher cap: tier 1 cap × 2 at tier 2, × 3 at tier 3 (20 and 30 with the default cap of 10).
  - The kept levels show as "(+10)" next to the level on its screen, and as "Lv 0/20 (+10 kept)" in the look-at panel.
- Health, damage and work count kept and current levels together, and each tier multiplies them by a further 1.25.
- A promoted NPC is never weaker than before, and it is healed to its new maximum health.
- **Promotion costs** XP levels and items:

| Promotion | Cost |
|---|---|
| tier 1 → 2 | 5 of your XP levels |
| tier 2 → 3 | 10 of your XP levels and items: for the eight classes their tool or weapon and 2 gold ingots, for every other NPC 3 gold ingots |

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/npc_promote_cost.png" width="420" alt="Promote button with its cost">

- The tier 3 item by class: soldier iron sword, archer bow, medic iron axe, commander iron command baton, farmer iron hoe, lumberjack iron axe, miner iron pickaxe, craftsman iron hammer. Every other NPC (courier, trader, priest, bard and the rest) pays 3 gold ingots and no tool.
- The items come from your inventory first, then from the warehouse of an armoury that serves the NPC.
- They must be undamaged, unenchanted and not renamed.
- Nothing is taken unless all of it can be paid. The button's help line says what is missing.
- Creative players promote for free. In survival only the owner can promote.
- Promoting early keeps fewer levels.
- Server owners can change all of it (`promotion_xp_levels`, `promotion_items_tier2`, `promotion_items_tier3`, `promotion_pay_from`, where 0 and empty mean free). See [[Configuration]].
- The look-at panel shows "Promote ready" when the button can be used.
- Tier 4 (magic and clockwork) is not in 2.0.0. See [[Known Issues and What Is Not In Yet|Known-Issues]].

## Archers and arrows

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/npc_archer_quiver.png" width="420" alt="Archer with its quiver">

- An archer has a **quiver** that holds 64 arrows per tier. Its screen shows the quiver beside the **Combat** heading, for example "Combat 64 / 64". Hover the count to read "Arrows 64 / 64". With no arrows and no armoury it says "free".
- **With real arrows** it shoots every 1.75 seconds, and each shot wears its bow.
- **With no arrows** it shoots a free arrow every 2.5 seconds, and the bow doesn't wear.
- **Special arrows** (tipped, spectral, other mods' arrows) go in its **off hand**. They are fired first, at targets that don't have their effect yet.
- An archer served by an armoury refills its quiver there once it is below half. See [[Warehouse Armoury|Warehouse-Armoury]].
- **Stand ground** (on its screen): on, it shoots from its spot and never walks to a target. Off, it walks closer to targets out of range or sight.
- Archers shoot up to 60 blocks, mounted archers half that (`archer_attack_range`).

## Medics

- A medic heals **players and NPCs only**, unless its **Heals all** switch is on. The switch is on the medic's screen and is off by default, also for medics in existing worlds. With it on, the medic also heals animals, pets, villagers and golems.

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/npc_medic_heals_all.png" width="420" alt="Medic screen with the Heals all switch">

- The command baton's **Heal** order makes the selected medics heal any target you aim at that they aren't hostile towards, whatever the switch says. See [[Commanding NPCs|Commanding-NPCs]].
- **Reach by tier:** each tier above the first lets a medic heal its patient from 1 block farther away (tier 4: 3 blocks), if it can see the patient. It stops there and faces the patient.
- **Amount by level:** a medic heals 0.5 x (1 + level x `npc_level_damage_multiplier`) health a second. The tier does not change the amount.
- With `medic_heal_scales` off, a medic heals 0.5 a second from right next to its patient, as in the original mod. Faction priests always heal that way.
- It treats the worst hurt first.
- With a hurt ally in range it heals before it chases enemies. It still fights back when attacked, obeys attack orders, follows you, answers the alarm and eats first.
- It picks enemies by itself only within 6 blocks, and goes back once it is 8 blocks from where it stood.
- Server owners can switch these off (see [[Configuration]]).

## Homes, food and safety

- A new worker, courier or other non-soldier makes its **town hall** its home and sleeps in the free bed nearest the hall (within 48 blocks). Soldiers keep the spot where you placed them.
- A home you set yourself (**Set home**) is never changed.
- NPCs eat from the town hall's food stock, or from the place their upkeep order names.
- An NPC with an upkeep order eats only from that place. When it is empty, the hungry NPC stays there and waits for food. It doesn't fight meanwhile, and it doesn't go to the town hall. Its look-at panel says "Hungry: no food".
- **In rain**, workers with a roof over their heads keep working, and look for cover near their work before going home. Couriers ignore rain.
- **Couriers and other non-fighters run from danger:** home, or to their town hall when the danger is at their home. They don't outrun a monster that chases them. Guards and walls are what keep them alive.
- NPCs stuck pushing each other in a doorway step aside after a few seconds and try again.

More on the [[Town Hall and Beds|Town-Hall-and-Beds]] page.

## NPCs from 1.0.x worlds (legacy NPCs)

- NPCs already in your world keep working as before.
- An old **Combat NPC** becomes whatever it holds: a sword makes a soldier, a bow an archer, an axe a medic, a baton a commander, a hammer an engineer.
- An old **Worker** still takes any tool, and its tool decides its job.
- Old **Combat NPC** and **Worker** spawner items still work, but they can't be crafted any more.
- An old worker served by an armoury needs a tool from you first. Once it holds a hoe, axe, pickaxe or hammer, the armoury serves it as a farmer, lumberjack, miner or craftsman.
- Archers from an old world start with an empty quiver. They shoot a free arrow every 2.5 seconds until an armoury fills their quiver, or until you put arrows in their off hand.

See [[Updating from 1.0.x|Updating-from-1.0]].

---
Back to [[Home]]
