# Warehouse Armoury

The Warehouse Armoury equips your NPCs from the warehouse's stock. NPCs in its range walk over when they are idle and take what they lack: weapons, tools, armour and arrows.

- **Recipe:** paper top middle. An iron ingot, a shield and an iron ingot across the middle. Planks in the other squares.
- **Place it inside a warehouse's work area.** Outside one it says "Not linked: place it in a warehouse".
- It serves your NPCs, and those of anyone whose NPCs you may command (for example teammates, see [[Compatibility]]).
- **Only the owner's team** can change its settings.
- Handing out gear costs no worker energy.
- The block has a weapon rack on its front and a red shield on its sides.

## How NPCs use it

- An NPC in range that lacks something walks to the armoury when it is idle, takes the best item the warehouse has for each empty slot, and goes back.
- An NPC on a Move order or at its post goes back there after the trip. One on a Guard order, or following you, leaves only to fetch a weapon or tool for an empty hand, then goes back.
- The armoury gives the **best** item of each kind. Worn items don't matter here:
  - melee weapons, axes and batons by attack damage, then enchantments, then durability left,
  - bows by enchantments, then durability left,
  - shields by durability left, then enchantments,
  - armour by armour and toughness, then enchantments, then durability left,
  - tools by speed, then enchantments, then durability left.
- It does not hand out food. NPCs eat from their town hall or upkeep place.
- When the warehouse has nothing an NPC lacks, the NPC waits ("Waiting: nothing in stock, N s") for up to 1 minute, or until the warehouse gets new gear. See [[Commanding NPCs|Commanding-NPCs]].

## What each class takes

| Class | Main hand | Also |
|---|---|---|
| Soldier | melee weapon | shield, armour |
| Archer | bow | armour, arrows (no shield) |
| Medic | axe | shield, armour |
| Commander | command baton | shield, armour |
| Farmer | hoe | armour (off by default) |
| Lumberjack | axe | armour (off by default) |
| Miner | pickaxe | armour (off by default) |
| Craftsman | hammer | armour (off by default) |

- Old NPCs from a 1.0.x world use the row of the class their held item gives them. A bare old Combat NPC uses the Soldier row.
- **A bare old Worker** has no row, since nothing says which tool it needs. Its Served row says "Old worker: give it a tool first". Once it holds a hoe, axe, pickaxe or hammer, it is served as a farmer, lumberjack, miner or craftsman. The armoury reads its hand each time.

## The tabs

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/new_armoury.png" width="420" alt="Armoury settings">
<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/new_armoury_served.png" width="420" alt="Armoury served list">

### Combat and Workers

- **Hand out: on / off** for the whole group.
- Each class row has a tile for its main gear, its shield and its armour: click one to switch it on or off for that class.
- The wells along the bottom show the best item in stock of each kind. Hover one to see how many there are.
- For each class: **Any** item of that kind, or **Only these** (put the items you allow in its slots. Empty slots match nothing.).
- Armour: **Any**, **These** or **No**. "Armour: all on / all off" sets armour for every row at once.

### Settings

| Setting | Default | What it does |
|---|---|---|
| Range | 32 | serves NPCs within 8 to 64 blocks (shift-click: 8 at a time) |
| Lowest tier | 1 | serves NPCs of this tier and up |
| Refill: all on / all off | | sets the **Armoury** switch of every NPC in range now. NPCs that come later keep their own |
| Renamed items | handed out | switch to **kept for you** to keep items renamed on an anvil in the warehouse |
| Special arrows | off | switch to **handed out** to give archers special arrows (tipped, spectral, other mods' arrows) for their off hand. Off, they get plain arrows only and keep special arrows they already hold until they are used up |
| Takes worn gear | off | NPCs leave gear worn below **Worn at** here, but only when a new one waits for them |
| Worn at | 10 % | 5 to 50 % durability |
| Upgrades | off | NPCs swap for clearly better gear, also gear you gave them by hand. The old item goes back into the warehouse |

- Armouries from the first beta also start with Special arrows off.

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/arm_special_arrows.png" width="420" alt="Armoury settings with the Special arrows switch">

- With Hand out off for both groups and Takes worn gear on, the armoury is a **drop-off only**: it hands nothing out and takes back worn gear.
- An NPC never leaves worn gear without a replacement, so it is never left bare.
- When a swap can't put the old item into the warehouse, the new one goes back and the old one stays: nothing is lost.

### Served

- Every NPC in range, with what it still lacks: "armed", "no armour", "no bow", "can't reach", "not served", "own gear".
- Hover a row for the reason, for example "None in the warehouse", "It can't walk to the armoury" or "Armoury is off in its screen".
- For archers, the quiver, for example "Arrows 64 / 64".
- The bottom line sums it up: "Serves 5 NPCs. 3 short."

## Use armoury, per NPC

Each NPC's screen has an **Armoury: on / off** switch.

- **On:** it gets its gear from the armoury, and its hand slot says "Refills from the armoury at …".
- **Off:** it takes nothing there, and you choose all its gear by hand.

## Arrows and the quiver

- At the armoury, an archer's **quiver** is filled with plain arrows up to its size (64 per tier).
- With **Special arrows: handed out**, an empty **off hand** gets a stack of the special arrow kind the warehouse holds most of. Rare kinds are kept for you. Renamed special arrows are handed out only with "Renamed items: handed out".
- An archer comes back to refill once its quiver is below half.
- With armoury arrows it shoots every 1.75 seconds. Without arrows it shoots a free arrow every 2.5 seconds. See [[NPCs|NPCs]].

---
Back to [[Home]]
