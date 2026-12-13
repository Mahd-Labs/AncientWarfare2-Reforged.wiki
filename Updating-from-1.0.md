# Updating from 1.0.x

**2.0.0 is the stable release.** 1.0.1 is the previous one. Download: [2.0.0 release page](https://github.com/Mahd-Labs/AncientWarfare2-Reforged/releases/tag/v2.0.0). Full notes, written for players coming from 1.0.1: [release notes](https://github.com/Mahd-Labs/AncientWarfare2-Reforged/blob/v2.0.0/docs/RELEASE-NOTES-2.0.0.md).

## Before you update

- **Back up your world before you open it in 2.0.**
- **There is no way back.** If you open a 2.0 world in 1.0.1 again, these are lost for good in every chunk that loads there, and 2.0.0 does not bring them back:
  - every faction NPC (their ids changed, the horses of mounted ones stay, riderless)
  - the faction entries of spawners. Those spawners make zombies from then on.
  - armoury, capital hall, warehouse port and network link blocks, and the armoury, warehouse port, network link, satchel charge and work pointer items
  - your NPCs' tiers, classes and kept levels
  - values you changed in config keys that only 2.0 has. They come back with their defaults.
- Chunks that do not load in 1.0.1 keep their content. Keep a backup from before the update.
- If your server runs ServerCore with an exclusion list that names 2.0 ids, 1.0.1 makes that list invalid.
- **Worlds from 1.0.0 and 1.0.1 load** with their blocks, NPCs, inventories, worksites and homes.
- **NeoForge 21.1.122 or newer** is needed. 1.0.1 and the betas ran on any NeoForge 21.1. On an older NeoForge the loader says a newer one is needed, so update NeoForge first.
- **On a server, every player needs the 2.0.0 file.**
- **If the versions differ:** a player with 1.0.x who joins a 2.0 server, or the other way round, gets "Connection Lost" with "Channel of mod "Ancient Warfare 2: Reforged" failed to connect". The log also names a NeoForge version. It means the Ancient Warfare versions differ, not NeoForge. Beta 3 and 2.0.0 join each other both ways.
- Don't keep an older `ancientwarfare-*.jar` next to the new one.
- **Claimed structures open by every flag now.** In an old world you can lose access to a structure where you claimed only some of its flags. Claim the other flags. See [[Living in a conquered structure|Living-in-a-conquered-structure]].
- **Your structure chance stays as it was.** An old `ancientwarfare-structure.toml` keeps `random_generation_chance` at 0.075. The new default is 0.04, about half as many single structures. Set it to 0.04 there, or delete the line, to get the new default.
- **Crafting stations** that had the old Worker or Combat NPC spawner recipe selected lose that selection. Pick the new recipe again.
- **Your own files in `config/ancientwarfare/registry`** replace the built-in file of the same name whole. A copy made from 1.0.1 keeps the old content: old faction names, target lists without the newer mobs, the research book and quill trades. Delete it, or make it again from the new built-in file. This includes an old copy of the in-game manual under `config/ancientwarfare/registry/manual`.
- **Private mailboxes:** a mailbox set to Private now opens only for the player who placed it and for operators, not for team mates. Private covers its screen, its names and its Private switch. A hopper on the box, a team mate's courier and breaking the block still reach its items. A mailbox with no owner stays open to everyone. In 1.0.1 anyone could open a private box.
- **Fish farm and fishing mods:** the fish farm now picks from the junk, treasure and fish tables itself. Items that other mods add to the main fishing table no longer reach the farm. A fishing rod still gets them.
- **Population cap:** a player may own 50 NPCs at first, and the cap grows as you conquer structures (small ones do not count). If you already have more, they all stay. Nothing is removed, but in survival a spawner places no new NPC of yours until you are under the cap. See [[Conquest]].
- **Deluxe Chunk Loader:** it keeps only chunks in the 5 x 5 around its own chunk. Chunks farther away in its list are dropped from the list on load.
- **Faction traders** that were saved with an empty trade list are removed when they load, as in 1.0.1.
- **Walled towns already in your world become capitals.** The first time a player walks into an Empire, Norska, Nogg, Sarkonid or Undead walled town, it gets a capital hall. From then on chests stay locked and digging is slow, and nobody in survival can place a town hall or claim a flag there, until the hall is claimed after every hostile faction NPC and spawner in the town is gone. A flag you claimed in 1.0.1 does not count for this: claim the hall too. A town you already cleared usually only needs the claim. See [[Conquest]].

## From 2.0.0-beta.3

- **Worlds from beta 3 load as they are, and your config keeps its values.**
- **Going back to beta 3** keeps your world as it is. Take a backup first all the same.
- **Beta 2, beta 3 and 2.0.0 work together.** The network version is unchanged. Give everyone the 2.0.0 file when you can.
- **The research station and research book** can no longer be crafted. Ones you have stay.
- **Quills and research notes** went the same way: no recipe, no trader, and loot tables no longer roll them. Two structures still hold one as fixed chest contents: a wooden quill in one of the coven witch houses and a research note in the town hall of unwalled Empire towns.
- **Private mailboxes** open only for the player who placed them and for operators, not for team mates (see above). In beta 3 anyone could open one.
- **Fish farm:** it gives fishing treasure again, and it no longer gets what other mods add to the main fishing table.
- **Your own files in `config/ancientwarfare/registry`** replace the built-in ones whole. A copy from a beta still has the research book and quill trades.

## From 2.0.0-beta.2

- **Worlds from beta 2 load as they are.** New config keys are added with their defaults. See [[Configuration]], "New in 2.0.0-beta.3".
- **Your structure chance stays as it was.** Beta 3 lowers the default `random_generation_chance` to 0.04 (was 0.075), about half as many single structures. An `ancientwarfare-structure.toml` that already exists keeps its own value. Set it to 0.04 there, or delete the line, to get the new default.
- **Beta 2, beta 3 and 2.0.0 work together.** A beta 2 player can join a beta 3 or 2.0.0 server, and a beta 3 or 2.0.0 player can join a beta 2 server. A player still on beta 2 sees the new lock and claim messages in English, and the replies of the operator commands `/awtown` and `/awcapital locate` as raw text keys. For that player a locked chest that is not a full block looks as if it breaks and then comes back. Give everyone the 2.0.0 file when you can.
- **Claimed structures open by every flag now.** See [[Living in a conquered structure|Living-in-a-conquered-structure]].
  - If you claimed only some of the flags of a structure, its chests can be locked for you now. Claim the other flags.
  - In a capital with its hall, the hall decides. Players who got in only through a flag of someone the hall holder is not friendly with lose that access.
  - Generated chests of a structure whose flag lay far away in an unloaded chunk used to be open to everyone. They are now locked once a chunk with one of its flags has loaded, until the flags are claimed.
  - Each flag joins its structure's record the first time its chunk loads.
- **Structures already in your world do not change.** Stand-ins, loot and the new biome rules work only in new chunks.

## From 2.0.0-beta.1

- **The network version changed in beta 2.** A beta 2 or beta 3 server refuses beta 1 clients, and a beta 2 or beta 3 client can't join a beta 1 server.
- Worlds from beta 1 load. New config keys are added with their defaults. See [[Configuration]], "New in 2.0.0-beta.2".
- Armouries from beta 1 start with **Special arrows** off, and medics with **Heals all** off.
- NPCs you already have stay, even above the new population cap. See [[Conquest]].

## What your old NPCs and items become

- **NPCs already in your world keep working as before.**
  - An old Combat NPC still becomes whatever it holds: a sword makes a soldier, a bow an archer.
  - An old Worker still takes any tool, and its tool decides its job.
- **Old Combat NPC and Worker spawner items** in your inventory still work and spawn these old-style NPCs. They can't be crafted any more. New NPCs are crafted by class (see [[NPCs]]).
- **An old worker at a Warehouse Armoury** needs a tool from you first. Once it holds a hoe, axe, pickaxe or hammer, the armoury serves it as that class.
- **Your archers shoot slower at first.** Archers from your old world start with an empty quiver. They shoot a free arrow every 2.5 seconds instead of every 1.75, until an armoury fills their quiver or you put arrows in their off hand.
- **The research book, research station, quills and research notes** stay in your world but have no function, and none of them can be crafted. Their tooltips say so.
- **Old faction NPC ids** with dots (for example `ancientwarfare:faction.soldier.elite`) still work in worlds, spawners, configs and commands such as `/summon`. The 1.12 `ancientwarfarenpc:` ids are refused in commands.
- **Homes:** NPCs from your 1.0 world keep the homes they had.
- **Max health:** NPCs whose max health grew with every restart in 1.0.x (when another mod boosts mob health) get the right max health on the first load, and keep their current health up to it.
- **Farm areas:** a farm whose area is wider than its size limit (the old 7 x 4 default, or after you take out a size upgrade) can now be moved and shrunk. The plots you ticked are kept when you move it.

## Two save bugs fixed in 2.0 only

Items in mailboxes, and items that hoppers, couriers or shift-clicks moved in and out of worksites and other machines, could be lost or doubled when their chunk unloaded. 2.0 fixes this. 1.0.x keeps these bugs.

## Config files

- `use_research_system` and `no_research_recipes` are gone. Nothing needs research.
- `npc_worker_max_level` and `npc_combat_max_level` keep their values. They are now the tier 1 caps.
- New keys are added with their defaults. See [[Configuration]].

## Where things moved

| In 1.0.x | In 2.0 |
|---|---|
| Research to unlock recipes | none: no item needs research, most are made in the crafting table |
| Siege weapons from the Engineering Bench after research | still the Engineering Bench (a few simple ammunition kinds also in the crafting table), without research |
| Combat NPC / Worker spawner | one spawner per class (soldier, archer, medic, commander, farmer, lumberjack, miner, craftsman) |
| Baton modes by sneak + scroll | still there, plus the command wheel (H) |
| Several separate screens per block | one screen with tabs |
| The trader's trades through "Adv. Gui" | **Trades** on the trader's screen |

---
Back to [[Home]]
