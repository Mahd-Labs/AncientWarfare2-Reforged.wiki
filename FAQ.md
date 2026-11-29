# FAQ

### My new NPC has nothing in its hands. Is that a bug?

No. In 2.0 every NPC arrives empty-handed. Give it its weapon or tool on its screen, or build a [[Warehouse Armoury|Warehouse-Armoury]] and let it fetch one.

### My worker stands around doing nothing.

Look at it (up to 8 blocks away) and read the [[look-at panel|Commanding-NPCs]]:
- **"Idle: no tool in hand":** give it the tool of its class.
- **"Idle: no worksite in range":** place a worksite of its job within its town hall's range, or send it to one with the baton or a Work Pointer.
- **"Idle at …: …":** the worksite has a problem; the reason follows.
- **"Hungry: no food":** fill the town hall's food stock or its upkeep chest.
- **"Waiting: …":** it is waiting before it tries again; see [[Commanding NPCs|Commanding-NPCs]].

### My farm does nothing.

Open it and read the status line at the bottom, or look at the block. Each status and its fix is listed under [[Worksites|Worksites]]. The most common ones:
- "Waiting for a worker": no worker at it and no generator;
- "Nothing to plant": no seeds;
- "Output full";
- "Blocked, maybe a land claim".

### Where is research? How do I unlock things?

There is no research in 2.0: every item can be crafted from the start. The research book and station still exist but do nothing. What research becomes is not decided yet.

### Why can't I craft siege weapons in the crafting table?

Siege weapons, their parts and most of their ammunition still use the **engineering station**. No research is needed. A few simple ammunition kinds (for example 10 kg stone shot) also craft in the crafting table.

### How do I promote an NPC?

Level it to 10, open its screen and press **Promote**. Only its owner can. It keeps its earned levels as a bonus. See [[NPCs|NPCs]].

### My archers shoot slowly.

Without real arrows an archer shoots a free arrow every 2.5 seconds; with arrows, every 1.75 seconds. Put arrows in its off hand, or let an armoury fill its quiver.

### The armoury doesn't arm an NPC.

Open the armoury's **Served** tab and hover the NPC's row. Common reasons:
- "None in the warehouse";
- "It can't walk to the armoury";
- "Armoury is off in its screen";
- "not served": its tier is below the armoury's lowest tier, or its group's Hand out is off;
- "Old worker: give it a tool first".

### Can I get the old light screens back?

Yes. In the game, open Game Menu → Mods → Ancient Warfare 2: Reforged → Config → Client Options, or set `classic_screens = true` in `config/ancientwarfare-npc-client.toml`. All the redesigned screens (the NPC screen, warehouse, armoury and the rest) keep their layout but use a light, vanilla-like look.

### The command wheel key clashes with another mod.

Change "Command wheel (with the baton)" in Controls. A mouse button works too.

### How do I let my friends use my NPCs and blocks?

Put them on your team: a vanilla scoreboard team, or an FTB Teams party (new, untested). See [[Compatibility]].

### How do I connect my warehouse to AE2 or Refined Storage 2?

Place a **Warehouse Network Link** in the warehouse's area, and put a storage bus (AE2) or an external storage (Refined Storage 2) on it. See [[Warehouse Port and Network Link|Warehouse-Port-and-Network-Link]].

### Can I go back to 1.0.1 after trying the beta?

Not without losses. If you open a beta world in 1.0.1, it deletes every faction NPC (the horses of mounted ones stay, riderless), and your own NPCs load but lose their tier and kept levels. Keep a backup from before the update. See [[Updating from 1.0.x|Updating-from-1.0]].

### Where do I report a bug?

https://github.com/Mahd-Labs/AncientWarfare2-Reforged/issues, not to the original authors. See [[Known Issues and What Is Not In Yet|Known-Issues]] for what to include.

---
Back to [[Home]]
