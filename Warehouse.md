# Warehouse

The warehouse is a storage network. A **control block** has a work area, and the blocks you place inside that area work together: storage blocks, interfaces, a crafting table, stock viewers, and the new [[Warehouse Armoury|Warehouse-Armoury]], [[Warehouse Port and Network Link|Warehouse-Port-and-Network-Link]].

## The blocks

| Block | Recipe | What it does |
|---|---|---|
| Warehouse Control Block | paper on top, two chests below it in the middle column, planks in the side columns | the heart: its screen shows and searches everything stored |
| Small Warehouse Storage | a chest in the centre, planks in the four corners | holds 576 items |
| Medium Warehouse Storage | as small, with iron ingots top and bottom middle | holds 1152 items |
| Large Warehouse Storage | as small, with iron ingots on all four sides of the chest | holds 1728 items |
| Warehouse Interface | paper, then a chest, in the middle column, and planks around them | keeps chosen items stocked from the warehouse, for pipes and couriers |
| Warehouse Crafting Table | paper, a crafting table and an iron ingot in the middle column, and planks at the sides | crafts from the warehouse's stock |
| Warehouse Stock Viewer | paper above an oak sign | shows how many of up to 4 items are stored |
| Warehouse Stock Linker | a routing order, paper and an oak sign, in a column | gives a redstone signal by stock levels |

- Place storage, interfaces, the crafting table and the viewer **inside the control block's work area**. A block outside the area is not part of the warehouse.
- A new warehouse's area starts at 5 x 4 blocks. Move and size it in its Bounds tab, as for [[Worksites|Worksites]].
- **Worker energy:** filling and emptying interfaces costs energy, like a worksite. A craftsman with a hammer at the control block gives it energy, and so does torque from a generator (see [[Torque Power|Torque-Power]]).

## The control block screen

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/warehouse_control_after.png" width="420" alt="Warehouse control block">

- **Stock:** everything the warehouse holds, with "Stored 1536 / 1728" at the bottom.
  - Click an item: one stack into your hand. Right-click: half a stack. Shift-click: into your inventory.
  - Click with an item in hand to put it in.
- **Sort:** by Name, Count or Wear, highest or lowest first.
- When it is full: "Full: add storage blocks in its area".

### Search syntax

Type into the search box:

| You type | It matches |
|---|---|
| `iron` | items whose name contains "iron" |
| `@create` | items whose mod id contains "create" (the part before the colon, as in `minecraft:stone`) |
| `#ingots` | items with a tag containing "ingots" |
| `$fire` | items whose tooltip contains "fire" |
| `iron ingot` | items that match **both** words |
| `iron\|gold` | items that match **either** word |

- Right-click the search box to empty it.
- While you hold Shift the list keeps its order, so shift-clicking items out doesn't move the rest.

## Storage blocks

- **Contents:** what this block holds.
- **Filters:** the items this block takes. Up to 10. With filters it takes only those items, and they go there before other blocks. With none, it takes any item.
  - "+ Filter", then click with an item to set it.

## Warehouse Interface

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/warehouse_interface_after.png" width="420" alt="Warehouse interface">

- **Keep here:** up to 9 items, each with an amount (0 to 576). The warehouse keeps that much of each in the interface.
- **Holds:** what is in it now.
- Pipes, hoppers and couriers take from it.
- **It takes in only items on its list.** To put other items into the warehouse with pipes or hoppers, use a [[Warehouse Port|Warehouse-Port-and-Network-Link]].

## Warehouse Crafting Table

- Crafts from the warehouse's stock instead of from your inventory.
- Outside a warehouse it says "No warehouse: place it in one".

## Stock viewer and stock linker

- **Stock viewer:** watches up to 4 items and shows how many are stored.
- **Stock linker:** gives a **redstone signal** when one of its lines is true, for example "On when Iron Ingot < 64".
  - Up to 4 lines. Click the sign for the next one (= > < ≥ ≤), right-click to go back. Any true line gives a signal.
  - **To link it:** sneak + right-click the warehouse control block with the linker item, then place it anywhere. Its tooltip shows which warehouse it is linked to.
  - When its warehouse is missing or not loaded, it gives **no** signal, whatever its lines say. Its lines are kept and work again once the warehouse is back.

## Getting items in and out

| Way | In | Out |
|---|---|---|
| Your hands (control block screen) | yes | yes |
| Couriers with a routing order | into a Warehouse Port set to In only or In and out (or an interface, for items on its list) | from an interface or a port |
| Pipes and hoppers | Warehouse Port | Warehouse Interface or Warehouse Port |
| Applied Energistics 2, Refined Storage 2 | Warehouse Network Link | Warehouse Network Link |

---
Back to [[Home]]
