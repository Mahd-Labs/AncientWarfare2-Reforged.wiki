# Capital recruits

A faction capital you have claimed trains a special combat NPC: a **recruit**. You pay for it in items at the capital hall and get a spawner item. A recruit is a soldier or an archer with a better profile from tier 1 and one ability of its own. This page explains which capital trains what, how to recruit, the abilities, what your NPCs fight, and the config.

## Which capital trains which recruit

Each capital trains one unit. You must claim the capital first. See [[Conquest]], section Capital halls.

| Capital | Recruit | Built on |
|---|---|---|
| Empire Walled City | **Knight** | soldier |
| Norska Walled Town | **Warband** | soldier |
| Nogg Walled Town | **Wizard** | archer |
| Sarkonid Walled Town | **Sapper** | soldier |
| Undead Walled Graveyard | none | |

## The profiles

A recruit fights with its class's numbers, changed as below. The changes count from tier 1, on top of its level and tier.

| Recruit | Health | Melee damage | Armour | Speed | Arrow damage |
|---|---|---|---|---|---|
| Knight | +15 % | | +4 | | |
| Warband | | +15 % (the whole hit, weapon included) | | +10 % | |
| Wizard | | | | +5 % | +20 %, times the tier bonus |
| Sapper | +10 % | | +3 | | |

- The Wizard is an archer whose arrows hit harder. Its ability is Hex, a thrown potion. With Ars Nouveau installed it may cast spells instead (see [The Wizard with Ars Nouveau](#the-wizard-with-ars-nouveau)).
- Each recruit also has one ability. See [Recruit abilities](#recruit-abilities).

## Recruiting

1. Claim the capital. The hall becomes your town hall for the whole town.
2. Open the capital hall's screen and choose the **Recruit** tab. The tab is there only on a capital that trains a unit, so the Undead capital has none.
3. The tab shows the unit, its profile, the **cost**, where the items come from, and your NPCs against your population cap. Items you are short of show their count in red.
4. Click **Recruit**. You get one spawner item for the unit. If your inventory is full, the item drops at your feet, and only you can pick it up.

- **The status line** at the bottom of the screen shows a click's result for 4 seconds, such as "Got a Knight spawner." Otherwise it shows what still stops you, or "Ready: click Recruit." It says the same when you point at the button or at the open Recruit tab.
- After a click the button stays greyed until the server answers, at most 2 seconds. After a purchase it stays greyed half a second more.
- A fast double click buys one recruit, not two. The server ignores a second click within half a second of a purchase at the same hall.
- While the Recruit tab is open, the hall's food slots are hidden: shift-click moves nothing into them or out of them.

- **Who may recruit:** the capital's holder and the holder's team (with FTB Teams: the holder's party).
- **Friends** of the holder may open the hall's screen and its Recruit tab, but cannot recruit.
  - With FTB Teams, a friend is a member of a party that the holder's party lists as an ally *and* that lists the holder's party as an ally in return. An alliance made by one side only does not count.
  - On the Recruit tab a friend sees the unit, its profile and the cost, without the counts of what they have.
  - In place of the payment lines it says "Only the holder's team recruits." The NPCs line is not shown, and the button stays greyed.
- Everyone else sees the read-only Capital screen, which says which unit the capital trains for its holder.
- **Stand at the hall:** within 8 blocks of the capital hall.
- **Population cap:** at the cap the button is greyed ("Population full: … NPCs").
- **Creative players** recruit for free and are not held to the cap. The side rule still applies.

### The cost

| Recruit | Default cost |
|---|---|
| Knight | 1 iron sword, 1 shield, 4 gold ingots, 1 food bundle |
| Warband | 1 iron axe, 4 gold ingots, 1 food bundle |
| Wizard | 1 bow, 8 lapis lazuli, 4 gold ingots, 1 food bundle |
| Sapper | 1 iron sword, 1 shield, 8 gunpowder, 4 gold ingots, 1 food bundle |

- Only undamaged, unenchanted, not renamed items count.
- Nothing is taken unless all of it can be paid.

### Where the items come from

- First from your **inventory**.
- Then from **one warehouse inside the capital**: the warehouse nearest the hall whose warehouse block stands inside the town, and whose owner lets you command it. Its storage may reach outside the town.
- The tab names that warehouse's owner and position, or says "No warehouse of your team here."
- Only loaded parts of the town are searched.
- Server owners can switch the warehouse off (`recruit_pay_from = "inventory"`).

## The recruit item

- The spawner item carries the unit's name, its profile, and "Recruited at the … capital." in its tooltip.
- Placing it works like any NPC spawner: the recruit is **yours** and **counts against your population cap**. At the cap, placing it is refused in survival and you keep the item.
- A recruit comes **with empty hands and no armour**. Equip it like any soldier or archer.

## Recruit abilities

Each recruit has one ability that it uses by itself in a fight.

| Recruit | Ability | Cooldown (default) |
|---|---|---|
| Knight | **Challenge** | 30 s |
| Warband | **Charge** | 15 s |
| Wizard | **Hex** | 12 s |
| Sapper | **Satchel charge** | 20 s |

### When a recruit uses its ability

- Only in a fight: the recruit must already have a target that it is hostile to. An ability never picks a target by itself.
- The recruit checks twice a second. It does not use its ability while it is using an item or sleeping.
- After each use the cooldown starts, even if the target was gone by then.
- Cooldowns are not saved. After a reload, or when the recruit's area loads again, the ability is ready.
- The NPC's screen shows the ability with "ready", "ready in … s" or "(switched off)". The spawner's tooltip names the ability and says in one line what it does.

### Challenge (Knight)

- **When:** at least 2 hostile mobs are within 8 blocks of the Knight, or an ally within 8 blocks is below half health.
- **What it does:**
  - Mobs within 8 blocks that are already attacking one of the Knight's allies turn on the Knight instead.
  - At most 6 mobs, nearest first.
  - A mob counts only if it can see the Knight and is at most 4 blocks higher or lower.
  - The Knight gets Resistance I for 10 seconds.
- **Allies** are the Knight's owner and NPCs of the owner's side or the owner's friends. Other players of the owner's team do not count as allies here.
- **Never pulled:**
  - mobs that are not attacking anyone,
  - players,
  - bosses (the `c:bosses` tag),
  - mobs in the entity tag `ancientwarfare:challenge_immune`, which is empty by default. Pack makers can add mobs to it.

### Charge (Warband)

- **When:** the target is 5 to 14 blocks away and the Warband is already walking to it on a path that reaches it. The Warband must be on the ground and not riding.
  - If the Warband has a home, the target must be within its home range.
  - Charge never starts a walk. A target the Warband cannot reach, such as one boxed in, gets no Charge.
- **What it does:**
  - For 3 seconds the Warband runs 40 % faster.
  - Its first swing in that time deals 30 % more damage and knocks back harder.
  - The first swing uses up the bonus, hit or miss.
  - The charge ends early if the Warband dies.

### Hex (Wizard)

- **When:**
  - the target is within 16 blocks and in sight,
  - no ally is within 2 blocks of the target.
  - The Wizard needs no bow for it.
- **What it does:** it throws a splash potion that comes down at the target:
  - **Slowness** at a target 8 or more blocks away that is not slowed yet,
  - else **Poison** at a target with 8 or more health that is not poisoned yet and can be poisoned (the undead cannot),
  - else **Weakness**.
- The potion affects only the Wizard's foes. See [What abilities never hurt](#what-abilities-never-hurt).

### Satchel charge (Sapper)

- **When:**
  - the target is 5 to 16 blocks away and the Sapper can see it,
  - no ally is within 4 blocks of the target.
  - The Sapper must not be riding a siege engine.
- **What it does:**
  - The Sapper throws a charge in an arc that comes down at the target's feet.
  - Where the charge hits a block or a creature, it stops and hurts nothing.
  - It lies there for 1.5 seconds with a hissing fuse, then explodes.
- The blast hurts and pushes only the Sapper's foes. By default it breaks no blocks and lights no fires.
- **Lost charges:**
  - A charge whose area unloads is gone without a blast.
  - So is a charge still around more than 6.5 seconds after the throw.

### What abilities never hurt

Hex and the satchel charge remember the thrower's side when they are thrown. They spare that side even if the thrower dies or unloads before the potion splashes or the charge goes off.

They never affect:
- the thrower and its owner, or anything either of them rides or carries,
- the owner's team and friends, and their NPCs,
- tamed animals of the owner's side, also while their owner is logged off or in another dimension,
- villagers, wandering traders, iron golems, snow golems and armour stands,
- things that are not creatures: dropped items, item frames, minecarts, siege engines,
- other players, unless the server allows PvP. With PvP off, the Wizard and the Sapper do not throw at a player at all,
- creatures the Wizard's or Sapper's class would not attack anyway. Faction NPCs are hit only when their faction is hostile to the owner.

The Wizard also holds its throw while one of its own side stands in the path to its target, and throws once the way is clear. A cow or the target's own mount in the way does not stop it.

### The satchel charge and blocks

With `sapper_charge_breaks_blocks = true` the blast may break blocks like a mob's explosion. That also needs the gamerule `mobGriefing`.

It never breaks:
- blocks with contents, such as chests, furnaces or worksites,
- TNT, and other blocks that would set off a blast of their own,
- blocks in the block tag `ancientwarfare:satchel_spares` (empty by default, and pack makers can add blocks),
- capital halls,
- unbreakable blocks,
- anything inside the area of a town hall whose chunk is loaded (any owner's), inside a capital, or inside a recorded structure.

A player town whose town hall is in an unloaded chunk is **not** protected.

With `sapper_charge_fire = true` as well, the blast also lights fires, again only with `mobGriefing` on. A fire can then spread like any fire, also into protected areas.

### Switching abilities off

- `recruit_abilities_enabled = false` switches all abilities off. Each ability also has its own switch.
- `capital_recruits_enabled = false` switches the abilities off too, with the profiles.
- A recruit whose AI is switched off uses no ability, and its screen says the ability is off.

### Ability config

In `ancientwarfare-npc.toml`, section `capital_recruits`:

| Key | Default | Range |
|---|---|---|
| `recruit_abilities_enabled` | true | |
| `knight_challenge_enabled` | true | |
| `knight_challenge_cooldown` | 30 | 5 to 600 seconds |
| `warband_charge_enabled` | true | |
| `warband_charge_cooldown` | 15 | 5 to 600 seconds |
| `wizard_hex_enabled` | true | |
| `wizard_hex_cooldown` | 12 | 5 to 600 seconds |
| `sapper_charge_enabled` | true | |
| `sapper_charge_cooldown` | 20 | 5 to 600 seconds |
| `sapper_charge_power` | 2.0 | 0.5 to 4.0 (a creeper's blast is 3) |
| `sapper_charge_breaks_blocks` | false | needs the gamerule `mobGriefing` |
| `sapper_charge_fire` | false | needs `sapper_charge_breaks_blocks` and `mobGriefing` |

- A number outside its range is set to the nearer end of the range.
- A value that is not a number gets the default.

Entity tag `ancientwarfare:challenge_immune` (empty) lists mobs that Challenge never pulls. Block tag `ancientwarfare:satchel_spares` (empty) lists blocks the satchel never breaks.

## The Wizard with Ars Nouveau

Ars Nouveau is optional. Without it the Wizard throws Hex, as above.

With Ars Nouveau installed, the Wizard casts Ars spells in place of Hex. It uses no mana.
- **Attack:** at a target within 16 blocks that it can see, with no ally within 2 blocks of the target, the Wizard turns to it and casts its attack spell. By default that is Projectile with Harm.
- **Self-heal:** while it has a target and its health is below half, it casts its heal spell on itself instead. By default that is Self with Heal.
- **Cooldown:** it follows the spell's cost. The default attack waits 9 seconds, the default heal 12 seconds.
- The spells spare the Wizard's side, as Hex does.

**Allowed glyphs.** A Wizard's spell may use only these 18 glyphs (all `ars_nouveau:`):
- Projectile and Self (the first glyph must be one of these: Projectile for the attack, Self for the heal),
- Harm, Heal, Wither and Wind Shear,
- the augments Accelerate, Decelerate, Amplify, Dampen, AOE, Extend Time, Duration Down, Extract, Fortune, Pierce, Randomize and Split.

**Ars Elemental.** With the add-on Ars Elemental installed, two of its glyphs are allowed as well: **Spark** (`ars_elemental:glyph_spark`) and **Envenom** (`ars_elemental:glyph_envenom`). The self-heal may hold neither.
- Spark damages the target and shocks it.
- Envenom poisons the target. The undead are not poisoned. Ars Elemental turns a second hit on a poisoned target into Venom, but a Wizard's casts come at least 5 seconds apart and the Poison is gone by then, so from a Wizard each hit puts on Poison again.

Any other glyph, also any other one from an Ars add-on, is dropped from the spell with a warning in the log. So is an unknown id or a glyph switched off in Ars Nouveau's own config. Without a usable attack spell the Wizard uses Hex.

| Key | Default | What it does |
|---|---|---|
| `wizard_ars_enabled` | true | on: the Wizard casts Ars spells instead of Hex. Off: Hex. `wizard_hex_enabled` still switches the Wizard's ability off |
| `wizard_ars_attack_glyphs` | `ars_nouveau:glyph_projectile`, `ars_nouveau:glyph_harm` | the attack spell, glyph ids in order |
| `wizard_ars_heal_glyphs` | `ars_nouveau:glyph_self`, `ars_nouveau:glyph_heal` | the self-heal spell. Empty: no self-heal |
| `wizard_ars_heal_below` | 0.5 | below this share of its health the Wizard heals itself (0.1 to 0.9) |
| `wizard_ars_cooldown_base` | 6 | seconds after each spell (1 to 600) |
| `wizard_ars_cooldown_per_cost` | 1 | seconds added for each 10 of the spell's cost, rounded up (0 to 60) |

The whole cooldown is kept within 5 to 600 seconds. All six keys are used only when Ars Nouveau is installed.

## What your NPCs fight

Your NPCs, recruits included, attack on sight the mobs on the built-in **hostile** list. It holds the vanilla monsters and those of many other mods.
- In this beta the list also has the pillager, ravager, drowned, bogged, zoglin, piglin brute, hoglin, breeze and phantom.
- The creeper, enderman, piglin and warden are left off on purpose: your NPCs leave them alone unless one hurts them or you.
- Faction NPCs use the hostile list too, or the **friendly** list: villagers, golems and similar. Bandits, pirates, the undead and other evil factions use the friendly list and attack those.

**Changing the lists.** A pack or server can replace the whole list file with its own copy at `config/ancientwarfare/registry/npc/target_lists.json`. That file replaces the built-in one completely, so start from a copy of it. It is read once at start-up: change it, then restart. `/reload` does not reach it.

**Server lists.** In `ancientwarfare-npc.toml`, section `npc_targets`, two lists are empty by default. Entries are mob ids (`minecraft:pillager`) or tags (`#minecraft:raiders`). An id without a namespace means `minecraft:`. They apply when you save the file, without a restart.

| Key | What it does |
|---|---|
| `extra_hostile_mobs` | your NPCs attack these on sight, on top of the hostile list. Factions that use the hostile list attack them too. Such a mob that attacks players also hunts your NPCs |
| `ignored_mobs` | no NPC picks these as a target on sight, and workers do not flee from them. NPC potions and recruit abilities leave them alone. Such a mob no longer goes for NPCs on sight, but still goes for players and villagers. Beats every other list |

- Your NPCs still fight an ignored mob that hurts them or you. Faction NPCs do not.
- An NPC that is fighting a mob when it becomes ignored lets go of it.
- A mod id that is not installed is skipped. A bad entry gives a warning in the log.

**Flying targets.** A melee NPC lets go of a target that stays more than 3.5 blocks above its feet, off the ground, for 5 seconds without coming within reach, such as a phantom overhead. It picks it again as soon as it lands or comes within reach. A target you ordered it to attack is never dropped this way, and one that hurts it is still fought. Archers are unchanged.

## Levels and promotion

- A recruit starts at tier 1.
- It levels and promotes exactly like its class (soldier or archer), at the same promotion cost. See [[NPCs]].
- Its profile stays through every tier. The Wizard's arrow bonus also grows with the tier bonus.

## Recruiting switched off

With `capital_recruits_enabled = false`:
- the Recruit tab refuses ("Recruiting is off."),
- recruits already placed keep their name, but fight with their class's plain numbers and use no ability,
- switching it on again brings their profiles and abilities back.

## Worlds without capitals

Operators can give recruits with a command. It needs no capital, so it also works when capital halls are off or a world has no walled towns.

| Command | What it does |
|---|---|
| `/awrecruit give <players> <knight\|warband\|wizard\|sapper> [count]` | gives each player 1 to 64 recruit spawner items, all of them, in as many stacks as needed. Each stack is delivered like a recruit from a hall (inventory, else at their feet). The reply says how many were given. Operators (permission level 2). |

## Config

In `ancientwarfare-npc.toml`, section `capital_recruits`:

| Key | Default | What it does |
|---|---|---|
| `capital_recruits_enabled` | true | capitals train recruits. Off: no recruiting at halls, and placed recruits fight with their class's numbers, use no ability and keep their kind |
| `recruit_profile_knight` | 1.15, 1.0, 4, 1.0, 1.0 | five numbers: health ×, melee damage ×, armour +, speed ×, arrow damage × |
| `recruit_profile_warband` | 1.0, 1.15, 0, 1.10, 1.0 | as above |
| `recruit_profile_wizard` | 1.0, 1.0, 0, 1.05, 1.20 | as above |
| `recruit_profile_sapper` | 1.10, 1.0, 3, 1.0, 1.0 | as above |
| `recruit_costs` | see [The cost](#the-cost) | one entry per unit: `<unit>=<count>*<item or #tag>,...`, up to 6 item kinds, counts 1 to 64 |
| `recruit_pay_from` | `inventory_then_warehouse` | or `inventory`: where the items may come from |

The ability keys are in [Ability config](#ability-config).

- **Profile limits:**
  - health, melee damage and arrow damage 0.1 to 10,
  - armour 0 to 30,
  - speed 0.5 to 2.
  A list without exactly five numbers uses the default, and the log says so.
- **Cost entries:** an entry with any bad item in it is dropped as a whole, with a warning in the log, and that unit uses its default cost. A unit never gets cheaper from a typo.
- The default costs use item tags: `#c:ingots/gold`, `#c:gems/lapis`, `#c:gunpowders` and `#ancientwarfare:food_bundle`.

## Known limits

- Ability cooldowns are not saved. A recruit whose area loads again starts with its ability ready.
- The warehouse search covers only the loaded parts of the capital.

---
See also [[Conquest]] and [[NPCs]]. Back to [[Home]]
