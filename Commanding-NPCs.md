# Commanding NPCs

You command NPCs in two ways. The **command baton** gives orders on the spot to the NPCs you selected. **Order items** (work, combat, upkeep, routing and trade orders) put a standing plan in an NPC's order slot.

## The command baton

- **Recipe (wooden):** a stick bottom left, an iron ingot in the centre and a plank top right, on a diagonal. Stone, iron, gold and diamond batons exist too.
- **Select NPCs:** right-click your NPCs with the baton. Right-click again to unselect.
- **The line below your crosshair** (with the baton in your main hand) shows the baton's mode, how many NPCs are selected, and the keys to run the mode and open the wheel.
- **Z** runs the current mode at whatever you aim at.
- **Sneak + scroll** steps to the next mode.
- A crafted baton starts in the **Move** mode.

### The modes

| Mode | What it does |
|---|---|
| Attack | sends the selected NPCs at what you aim at, or to attack around a block |
| Heal | the selected medics heal what you aim at (any creature they aren't hostile towards), even with their Heals all switch off. Other selected NPCs are left out, and the preview says so |
| Move | sends them to the block you aim at. Aimed at a creature, they guard it (aimed at a horse, they ride it, and aimed at the horse it rides, it gets off) |
| Set home / Clear home | makes the block you aim at their home. Clear home makes workers' town hall their home again, and fighters (or NPCs without a town hall) make the spot where they stand their home |
| Set upkeep / Clear upkeep | makes the block you aim at their food place, or forgets it |
| Assign work / Clear work | sends the selected workers to the worksite you aim at, or takes them off it |
| Follow me / Stop following | they follow you wherever you go, or stop |
| Clear command | cancels their baton orders |

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/wheel_heal.png" width="420" alt="Command wheel with the Heal mode">

- **An NPC can't guard itself.** A guard order aimed at one of the selected NPCs is refused for that NPC. The others guard it, and the chat says so.
- Clear home, Clear upkeep, Clear work, Follow me, Stop following and Clear command work without aiming at anything.

## The command wheel

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/new_command_wheel.png" width="420" alt="Command wheel">

Press **H** with the baton in your main hand.

- The wheel shows every baton command. The upper part holds the ones that act on what you aimed at, and the lower part holds the ones that work anywhere.
- It also lists the selected NPCs and what each is doing (working, guarding, asleep, fighting…).
- The bottom line says exactly what a pick will do, for example "Move 3 selected to …".
- **Every pick becomes the baton's mode,** so Z repeats it later at a new aim.
- **On pick** switch (click it, or press Tab):
  - **Apply and run** (the default): a pick runs at once, at what you aimed at when you opened the wheel.
  - **Apply**: a pick only sets the mode, and Z runs it.
  - The choice is remembered.
- **Hold H** and release over a command, or **tap H** and click one.
- H again, the inventory key, right-click or Esc close the wheel without a change.
- Change the key in Controls ("Command wheel (with the baton)"). A mouse button works too.

## Sending a worker to a worksite

A worker looks for work by itself across its town hall's whole range. To choose the site yourself:

- **With the baton:** select the workers, then use **Assign work** on the worksite.
- **With a Work Pointer:** press **Pointer** on the worker's screen to get one, then right-click the worksite with it.
  - The pointer is for one use and only for you. It runs out after 5 minutes or when dropped.
- The worker's screen then shows "Works at: …" with a button to clear it. The worksite's **Workers** tab lists it.
- A worker sent to a site with no work waits there.
- A work order item in its order slot still comes first.
- The chat tells you when a worker can't work there (wrong job or tool, or someone else's worksite).

## Following

- **Follow** on the NPC's screen, **sneak + right-click** the NPC, or the baton's **Follow me** mode.
- Following NPCs show "Following <you>" in the look-at panel.

## Order items

Each order is a paper with a dye on a plank (dye on top, paper in the middle, plank below):

| Order | Dye | For |
|---|---|---|
| Work order | grey | workers: the worksites they work at, in turn |
| Combat order | red | fighters: the points they patrol, in order, then back to the first |
| Upkeep order | black | any NPC: the chest it takes its food from |
| Routing order | light grey | couriers: what they carry and where |
| Trade order | green | traders: what they sell, where they walk, what they restock |

- **To add a place:** hold the order, look at the block and press **Z**. The chat says "Position added". For the upkeep order it says "Upkeep Point set."
- **To open the order:** use it (right-click).
- **To give it to an NPC:** put it in the matching order slot on the NPC's screen.

### Work order

- **Mode:**
  - **Next when idle:** works a point until it has no work, then the next.
  - **First point with work:** goes to the first point in the list that has work.
  - **Wait full timer:** stays at each point for its time, then the next.
- **Shift:** Day (works by day, sleeps at night) or Night.
- **Time at point** (only for Wait full timer): ± 15 s per click, shift ± 1 minute, up to 60:00 by clicks. Double-click to type a longer time.
- Rows move with ▲ ▼ and are removed with ✘.

### Upkeep order

- The chest, the face it takes food through, and how much food it takes: enough for 1 to 60 minutes awake.

### Routing order

- A courier walks the points in order. At each point it puts items away or takes them.
- **Side:** the face of the block the courier reaches it through. It starts as the face you looked at when you pressed Z. A worksite's Output is on its bottom face, so set **Down** to empty it. See [[Worksites]].
- **Where it puts items:** into a Warehouse Port set to In only or In and out, or into a Warehouse Interface for items on its list, not into a storage block. See [[Warehouse]].
- **Hints:** the screen's help line warns when the selected point is a Warehouse Port set to Out only on a point that puts items in, or a block face with no item slots. Mailboxes and worksites get no face warning.
- **Put** actions: Put Any, Put Exact, Put Except, Put Ratio, Fill Upto, Fill Minimum.
- **Take** actions: Take Any, Take Exact, Take Except, Take Ratio, Take Upto, Take Minimum.
- **Wear** and **Tags** switches decide whether worn items and enchantments must match.

### Trade order

Three tabs:
- what the buyer pays and gets ("2 Emerald for 6 Bread": pay 2 emeralds, get 6 bread),
- where it walks, in order, how long it waits and where it eats,
- what it puts away and restocks.

See [[Traders and Factions|Traders-and-Factions]].

## The look-at panel

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/new_look_at_panel.png" width="560" alt="Look-at panel">

Look at one of your NPCs or worksites, up to 8 blocks away, and a small panel shows what it is doing.

- **Sneak** for more lines.
- Other players' NPCs show only their name and job, their worksites only name and owner, and only when you can see them.
- **Turn it off** in the client config (`glance_overlay`), or bind a key to "Look-at panel on/off" in Controls.

**For an NPC:**
- First line: name, job, level / cap and tier, for example "Lv 3/10 T1" or "Lv 0/20 (+10 kept) T2".
- Then what it is doing:
  - Working at …
  - Idle at …: …
  - Idle: no tool in hand
  - Idle: no worksite in range
  - Fighting …
  - Guarding its post
  - Patrolling (combat order)
  - Going back to its post (… m)
  - Following …
  - Asleep
  - Fleeing!
  - Sheltering from the rain
  - Hungry: no food
- Also its food, its home ("Home: town hall", "set by you" or "where it was placed") and where it works.
- For archers, "Arrows 64 / 64" (the quiver, not counting special arrows in the off hand), or "Free arrows (slow)" when it has none.
- "Promote ready" when it can be promoted.

**For a worksite:** its owner, its workers, its output ("Output 5/27"), its power, and what it is skipping, if anything.

## What the wait lines mean

When an NPC waits before trying something again, the panel says why and how many seconds are left, counting down: **"Waiting: <reason>, <seconds> s"**, for example "Waiting: can't reach the armoury, 10 s".

| Reason | Why | When it tries again |
|---|---|---|
| can't reach the armoury | it found no path to its armoury | after 10 s, then 30 s, 60 s, then every 2 minutes. NPCs stuck in the same spot take turns |
| nothing in stock | the warehouse has nothing it lacks | lasts up to 1 minute, and ends as soon as the warehouse gets new gear |
| can't reach <worksite> | it got no closer for 10 s to a worksite it picked itself (a worksite you assigned is never given up) | after 30 s, then 60 s, then every 2 minutes |
| no bed it can reach | no free bed near its town hall that it can walk to | after 1 minute, then after 2 |

- An armoury wait ends when the NPC is carried or teleported more than 4 blocks (its own walking doesn't count), gets a new order or a change to its gear, or when an armoury is placed or linked in range.
- Placing a bed, or giving it a new home, ends a bed wait.
- Giving the worker a baton order or a new work order makes it try again at once.

---
Back to [[Home]]
