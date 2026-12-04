# Updating from 1.0.x

**Version 1.0.1 stays the stable, recommended file.** The 2.0 beta is for players who want to try the redesign. Download and full notes: [2.0.0-beta.3 release page](https://github.com/Mahd-Labs/AncientWarfare2-Reforged/releases/tag/v2.0.0-beta.3), released 2026-12-03.

## Before you update

- **This is a beta, on the beta channel.** If you just want to play, stay on 1.0.1.
- **Back up your world before you open it in the beta.** Better still, play the beta in a new world or on a copy.
- **There is no way back.** If you open a beta world in 1.0.1 again, 1.0.1 deletes every faction NPC (their ids changed, but the horses of mounted ones stay, riderless), and your own NPCs load but lose their tier and kept levels. Keep a backup from before the update.
- **Worlds from 1.0.0 and 1.0.1 load** with their blocks, NPCs, inventories, worksites and homes.
- **On a server, every player needs the same beta file.**
- Don't keep an older `ancientwarfare-*.jar` next to the new one.

## From 2.0.0-beta.2

- **Worlds from beta 2 load as they are.** New config keys are added with their defaults. See [[Configuration]], "New in 2.0.0-beta.3".
- **Your structure chance stays as it was.** Beta 3 lowers the default `random_generation_chance` to 0.04 (was 0.075), about half as many single structures. An `ancientwarfare-structure.toml` that already exists keeps its own value. Set it to 0.04 there, or delete the line, to get the new default.
- **Beta 2 and beta 3 work together.** A beta 2 player can join a beta 3 server and a beta 3 player can join a beta 2 server. A player still on beta 2 sees some new messages in English, and a locked chest that is not a full block looks as if it breaks and then comes back. Give everyone the beta 3 file when you can.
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
- **The research book and research station** stay in your world but do nothing now. Their tooltips say so.
- **Old faction NPC ids** with dots (for example `ancientwarfare:faction.soldier.elite`) still work in worlds, spawners, configs and commands such as `/summon`. The 1.12 `ancientwarfarenpc:` ids are refused in commands.
- **Homes:** NPCs from your 1.0 world keep the homes they had.
- **Max health:** NPCs whose max health grew with every restart in 1.0.x (when another mod boosts mob health) get the right max health on the first load, and keep their current health up to it.
- **Farm areas:** a farm whose area is wider than its size limit (the old 7 x 4 default, or after you take out a size upgrade) can now be moved and shrunk. The plots you ticked are kept when you move it.

## Two save bugs fixed in the beta only

Items in mailboxes, and items that hoppers, couriers or shift-clicks moved in and out of worksites and other machines, could be lost or doubled when their chunk unloaded. The beta fixes this. 1.0.x keeps these bugs.

## Config files

- `use_research_system` and `no_research_recipes` are gone. Nothing needs research.
- `npc_worker_max_level` and `npc_combat_max_level` keep their values. They are now the tier 1 caps.
- New keys are added with their defaults. See [[Configuration]].

## Where things moved

| In 1.0.x | In 2.0 |
|---|---|
| Research to unlock recipes | none: every item is craftable from the start, most in the crafting table |
| Siege weapons from the engineering station after research | still the engineering station (a few simple ammunition kinds also in the crafting table), without research |
| Combat NPC / Worker spawner | one spawner per class (soldier, archer, medic, commander, farmer, lumberjack, miner, craftsman) |
| Baton modes by sneak + scroll | still there, plus the command wheel (H) |
| Several separate screens per block | one screen with tabs |
| The trader's trades through "Adv. Gui" | **Trades** on the trader's screen |

---
Back to [[Home]]
