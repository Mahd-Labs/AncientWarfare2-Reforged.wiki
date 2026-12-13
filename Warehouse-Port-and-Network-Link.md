# Warehouse Port and Network Link

Two blocks connect a [[Warehouse]] to the outside. The **Warehouse Port** is for pipes and hoppers. The **Warehouse Network Link** is for Applied Energistics 2 and Refined Storage 2. Both go **inside a warehouse's work area**. Outside one they say "Not linked: place it in a warehouse".

Only the owner's team can change their settings.

## Warehouse Port

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/port_linked.png" width="420" alt="Warehouse Port">

- **Recipe:** paper top middle, a hopper in the centre, planks in the other squares.

### Modes

| Mode | What pipes, hoppers and couriers can do |
|---|---|
| **Out only** (the default) | take items out of the warehouse, no worker energy needed. Nothing can be put in |
| **In only** | put items in. It can't empty the warehouse |
| **In and out** | both |

- **Couriers:** a courier puts items into a port only when it is set to In only or In and out. At an Out only port it puts nothing in, says nothing and walks on to its next point. The routing order screen warns about such a point.

Gold marks on the block show In, red marks show Out, on every side.

### Filter

- **Allow:** only the items in the filter pass. **Block:** these items never pass. An empty filter lets everything through.
- Nine slots. The filter ignores wear, so a used sword in it lets every sword of that kind through, however worn. Enchanted or renamed items must match the filter item's enchantments and name.

### What other mods see

- One stack of each kind, in at most **54 slots**. The bottom line says "Shows 3 of 3 kinds".
- Items that don't stack show one slot per item, up to 9 of a kind.
- An In port on a high-priority storage bus (Applied Energistics 2) gets everything the network takes in. Items already stored elsewhere stay where they are. Use the filter, or a low priority.
- An import bus on an Out port takes only what its network can hold. When the network is full it stops, and nothing is lost.
- For AE2 or Refined Storage 2, use a Network Link instead.

## Warehouse Network Link

<img src="https://raw.githubusercontent.com/wiki/Mahd-Labs/AncientWarfare2-Reforged/img/new_network_link.png" width="420" alt="Warehouse Network Link">

- **Recipe:** paper top middle. Redstone, a hopper and redstone across the middle. Planks in the other squares.
- Put a **storage bus** (Applied Energistics 2) or an **external storage** (Refined Storage 2) on it. Your terminal or grid then shows the warehouse's whole stock with **true counts**. The bottom line says "Shows 40 kinds, true counts".
- It has the port's modes (Out only by default) and filter:
  - **Out:** the network takes items out here. It can't put anything in.
  - **In:** the network puts items in here. This makes the warehouse's interfaces strict.
  - **In and out:** both.
- Anyone on the network can take items. Only the owner's team can change the link.
- Pipes and hoppers can't attach to the link: use a port.
- **One link per network:** two links count everything twice.
- **Link or export bus to the same network, not both:** don't also export from that network back into the same warehouse, or items go round in circles.
- Without either mod the link does nothing, and says "Needs AE2 or Refined Storage." (the in-game text).

---
Back to [[Home]]
