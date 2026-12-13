# Traders and Factions

## Your own traders

A trader NPC walks a route with a **trade order** and sells to players.

- **Spawner recipe:** two gold ingots in the left column, a food bundle top middle, white wool bottom middle and a book bottom right (top right stays empty).
- **Trade order recipe:** green dye, paper and a plank, in a column.
- Put the trade order in the trader's order slot. The order has three tabs:
  - **Trades:** what it sells and for what, for example "2 Emerald for 6 Bread". Click with an item to set what the buyer pays and gets. Rows move with ▲ ▼.
  - **Route:** where it walks, in order, how long it waits at each point, and at which point it takes its food.
  - **Restock:** what it puts away, and what it takes to restock.
- Players trade with it from its screen (**Trades** on the NPC's screen, or right-click it as another player).
  - You, your team and your friends get the NPC's screen with a right-click. Everyone else gets the trade screen.
- **Food:** a trader trades with other players only while it has food. A trader placed from a newly crafted spawner starts with none, so feed it first (the route point where it takes its food). A hungry trader tells a customer "This trader is hungry and won't trade until it is fed."

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/trade_order_after.png" width="420" alt="Trade order">

## Trading with a trader

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/trade_owned_after.png" width="420" alt="Trader screen">

- The trades are a list at the top. Pick one to see **You pay** and **You get**, then press **Trade**.
- When a trade is greyed, the line below says why (for example, what you lack).
- One player trades with a trader at a time. Anyone else is told "This trader is busy with another player."
- The trader's stock can't be taken or filled through the trade screen. Only a trade moves it.
- If the owner changes the trades while your screen is open, your next **Trade** trades nothing and the list shows the new trades. Pick again and press Trade.

## Factions

The world holds the towns, villages, camps and castles of many factions. Their NPCs include soldiers, archers, cavalry, leaders, priests, spellcasters, siege engineers, bards, traders and civilians.

### Standing

Each player has a **standing** with each faction:
- **Below 0:** the faction is hostile, and its NPCs attack you.
- **0 or more:** neutral or friendly.
- **Trading** with a friendly faction's trader raises your standing by 2. **Killing** one of its NPCs lowers it, by 10 to 50 depending on the faction.
- Standing with the hostile factions is fixed and never changes.
- Where you start (the bundled defaults, which servers can change):
  - **Friendly at 50:** Nogg, Reiksgard, Good, Elf, Dwarf.
  - **Friendly at 20:** Shakayana, Zamurai, Guild, Wizardly, Amazon, Sealsker, Vyncan, Hobbit, Ent, Gnome.
  - **Hostile at −1000:** every other faction, for example Empire, Norska, Sarkonid, Xoltec, Witchbane, Buffloka, Zimba, Orc, Brigand, Pirate, Undead and Demon.
- Factions are also hostile or friendly to each other. The factions that are hostile to the lizardmen now fight them too. A copy of `registry/npc/factions.json` in your config folder that still says "lizardmen" keeps the old behaviour, and the server log names it. Change it to "lizardman" there.
- Operators can read a player's standings with `/awfaction get <player>`. Servers can set other starting standings in `ancientwarfare-npc.toml` (`starting_faction_standings`). This works only for factions whose standing can change (the friendly ones), and the hostile factions always start at −1000.

### Faction traders

- Faction traders sell the trades they came with: those of their structure, or of a template an operator picked in creative.
- A trade that sells the research book or a quill is removed when the faction trader loads, also one set up by hand in creative.
- Each trade can be made a few times and then **refills over time**. A sold-out trade says "Sold out. Refills in …".
- Trades that name items from mods you don't have are left out.
- A faction trader trades with one player at a time, and anyone else is told it is busy.

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/trade_faction_after.png" width="420" alt="Faction trader">

### Conquering a structure

Many faction structures have a **protection flag**.

- While its flags are unclaimed, you can't open the structure's chests. A click on a locked chest says on the action bar what is missing, for example "Claim every flag of this place to open this. 2 left."
- A structure with several flags opens for you when every one of its flags is claimed by you or your side.
- Right-click the flag to claim it. This works only when no hostile NPC and no spawner is left inside the structure. Otherwise the closest enemy or the spawner is marked for a moment.
- Once claimed, the message says "You have conquered <structure>", the flag is yours, and the structure's sound blocks go quiet. When other flags of the structure are still unclaimed, it adds how many are left before its chests open.
- A claimed structure counts as a conquest, which raises your population cap and town hall reach. See [[Conquest]] and [[Living in a conquered structure|Living-in-a-conquered-structure]].

## Creative: setting up a faction trader

- In creative mode, a **sneak click** on another player's trader opens its NPC screen, where you can promote it for free. A plain click still opens the trade screen.
- In creative mode, a faction trader's setup screen lets you choose a trade template. Picking one gives the trader that template's trades and keeps it where it is.
- A template none of whose trades can be used in your game is refused, and the screen says so.
- A trader you set up yourself stays in the world even when you remove all its trades. A trader that nobody set up, and that has no trades, leaves as before.

---
Back to [[Home]]
