# FAQ

### My new NPC has nothing in its hands. Is that a bug?

No. In 2.0 every NPC arrives empty-handed. Give it its weapon or tool on its screen, or build a [[Warehouse Armoury|Warehouse-Armoury]] and let it fetch one.

### My worker stands around doing nothing.

Look at it (up to 8 blocks away) and read the [[look-at panel|Commanding-NPCs]]:
- **"Idle: no tool in hand":** give it the tool of its class.
- **"Idle: no worksite in range":** place a worksite of its job within its town hall's range, or send it to one with the baton or a Work Pointer.
- **"Idle at …: …":** the worksite has a problem, and the reason follows.
- **"Hungry: no food":** fill the town hall's food stock or its upkeep chest.
- **"Waiting: …":** it is waiting before it tries again. See [[Commanding NPCs|Commanding-NPCs]].

### My farm does nothing.

Open it and read the status line at the bottom, or look at the block. Each status and its fix is listed under [[Worksites|Worksites]]. The most common ones:
- "Waiting for a worker": no worker at it and no generator,
- "Nothing to plant": no seeds,
- "Output full",
- "blocked, maybe a land claim".

### Where is research? How do I unlock things?

There is no research in 2.0: no item needs research. The research book, research station, quills and research notes still exist but have no function, and none of them can be crafted.

### Why can't I craft siege weapons in the crafting table?

Siege weapons, their parts and most of their ammunition still use the **Engineering Bench**. No research is needed. A few simple ammunition kinds (for example 10 kg stone shot) also craft in the crafting table.

### How do I promote an NPC?

Level it to 10, open its screen and press **Promote**. Only its owner can, and it costs XP levels (and items for tier 3). It keeps its earned levels as a bonus. See [[NPCs|NPCs]].

### My archers shoot slowly.

Without real arrows an archer shoots a free arrow every 2.5 seconds. With arrows, every 1.75 seconds. Put arrows in its off hand, or let an armoury fill its quiver.

### The armoury doesn't arm an NPC.

Open the armoury's **Served** tab and hover the NPC's row. Common reasons:
- "None in the warehouse",
- "It can't walk to the armoury",
- "Armoury is off in its screen",
- "not served": its tier is below the armoury's lowest tier, or its group's Hand out is off,
- "Old worker: give it a tool first".

### Can I get the old light screens back?

Yes. In the game, open Game Menu → Mods → Ancient Warfare 2: Reforged → Config → Client Options, or set `classic_screens = true` in `config/ancientwarfare-npc-client.toml`. All the redesigned screens (the NPC screen, warehouse, armoury and the rest) keep their layout but use a light, vanilla-like look.

### The command wheel key clashes with another mod.

Change "Command wheel (with the baton)" in Controls. A mouse button works too.

### How do I let my friends use my NPCs and blocks?

Put them on your team: a vanilla scoreboard team, or an FTB Teams party. See [[Compatibility]].

### How do I connect my warehouse to AE2 or Refined Storage 2?

Place a **Warehouse Network Link** in the warehouse's area, and put a storage bus (AE2) or an external storage (Refined Storage 2) on it. See [[Warehouse Port and Network Link|Warehouse-Port-and-Network-Link]].

### Can I go back to 1.0.1 after trying 2.0?

Not without losses. If you open a 2.0 world in 1.0.1, it deletes every faction NPC (the horses of mounted ones stay, riderless), and your own NPCs load but lose their tier and kept levels. Keep a backup from before the update. See [[Updating from 1.0.x|Updating-from-1.0]].

### Why can't I place another NPC?

You are at your population cap (50 at the start). Conquer generated structures by claiming their protection flags to raise it. See [[Conquest]].

### How do I get a Knight, Warband, Wizard or Sapper?

Claim the faction capital that trains it (Empire, Norska, Nogg or Sarkonid), then use the **Recruit** tab on its capital hall. It costs items, not XP. Each one has an ability it uses in a fight. See [[Capital recruits|Capital-recruits]].

### Why don't my NPCs attack creepers?

Creepers, endermen, piglins (not piglin brutes or zombified piglins) and wardens are left off the hostile list on purpose. Your NPCs still fight one that hurts them or you. See [[Capital recruits|Capital-recruits]], "What your NPCs fight".

### Why can't I place a town hall in a walled town?

Walled faction towns are capitals. Until someone claims the town at its capital hall, nobody in survival can place a town hall or claim a flag there ("Claim this capital at its capital hall first."). After the claim, only the claimer's side can. See [[Conquest]].

### Why won't my trader trade?

- **It is hungry.** A trader trades with other players only while it has food, and a newly crafted one starts with none. Customers are told "This trader is hungry and won't trade until it is fed." Feed it at the route point where it takes its food.
- **It is busy.** Only one player trades with it at a time. The others are told "This trader is busy with another player."
- **You are its owner, on its team or a friend.** A right-click then opens its NPC screen. Use **Trades** there.
- See [[Traders and Factions|Traders-and-Factions]].

### Where do I report a bug?

https://github.com/Mahd-Labs/AncientWarfare2-Reforged/issues, not to the original authors. See [[Known Issues and What Is Not In Yet|Known-Issues]] for what to include.

---
Back to [[Home]]
