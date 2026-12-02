# Updating from 1.0.x

**Version 1.0.1 stays the stable, recommended file.** The 2.0 beta is for players who want to try the redesign. Download and full notes: [2.0.0-beta.2 release page](https://github.com/Mahd-Labs/AncientWarfare2-Reforged/releases/tag/v2.0.0-beta.2).

## Before you update

- **This is a beta, on the beta channel.** If you just want to play, stay on 1.0.1.
- **Back up your world before you open it in the beta.** Better still, play the beta in a new world or on a copy.
- **There is no way back.** If you open a beta world in 1.0.1 again, 1.0.1 deletes every faction NPC (their ids changed, but the horses of mounted ones stay, riderless), and your own NPCs load but lose their tier and kept levels. Keep a backup from before the update.
- **Worlds from 1.0.0 and 1.0.1 load** with their blocks, NPCs, inventories, worksites and homes.
- **On a server, every player needs the same beta file.**
- Don't keep an older `ancientwarfare-*.jar` next to the new one.

## From 2.0.0-beta.1

- **The network version changed.** A 2.0.0-beta.2 server refuses beta 1 clients, and a 2.0.0-beta.2 client can't join a 2.0.0-beta.1 server. The server and every player need the same 2.0.0-beta.2 file.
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
