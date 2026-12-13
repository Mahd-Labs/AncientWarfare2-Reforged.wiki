# Torque Power

Torque is the mod's power. A generator makes it, shafts carry it, and a worksite or warehouse that gets it works without a worker at the block. Every recipe here works in the ordinary crafting table.

## Parts

- **Wooden Torque Shaft:** three planks in a column.
- **Iron Gear Set:** iron ingots in the four corners and in the centre.
- **Wooden Gear Set:** four sticks in the corners and one plank in the centre.
- **Iron Torque Shaft:** three iron ingots in a column.
- **Steel Ingot:** coal above an iron ingot.
- **Steel Torque Shaft:** three steel ingots in a column.
- **Steel Gear Set:** steel ingots in the four corners and in the centre.

## Generators

| Generator | Recipe | What it needs |
|---|---|---|
| Stirling Generator | iron ingots across the top, Iron Gear Sets across the middle, then iron ingot, Iron Gear Set, iron ingot | fuel: anything that burns in a furnace |
| Hand Cranked Torque Generator | iron ingot, Iron Gear Set, iron ingot. Iron Gear Set, iron ingot, Iron Gear Set. Three iron ingots | a craftsman with a hammer working at it |
| Waterwheel Generator | plank, Iron Gear Set, plank. Iron Gear Set, Wooden Gear Set, Iron Gear Set. Plank, Wooden Gear Set, plank | open space and water behind it (see below) |
| Windmill Controller | planks across the top and bottom, Wooden Gear Set, plank, Wooden Gear Set across the middle | a finished wall of Windmill Blades behind it (see below) |
| Windmill Blade | sticks in the corners and the centre, white wool on the four sides | |

- The Stirling Generator burns one item when its store is not full and makes torque while it burns. It holds up to 1600. Its screen says "No fuel: add coal, wood or the like." when it is empty.
- You can also crank the Hand Cranked Torque Generator yourself. Switch a hammer to "Use Item to Work at Worksite" (see the hammer below), then sneak and right-click the generator.
- A generator gives its torque out of its **front** face only. Generators always face sideways, never up or down.
  - **Stirling Generator and Hand Cranked Torque Generator:** the front points the way you looked when you placed it.
  - **Waterwheel Generator and Windmill Controller:** the front points back at you. The wheel or the blades go on the far side.

### Waterwheel

- The wheel turns in the space **behind** the generator, on the side away from you when you placed it.
- Leave the block behind the generator and the block above that one empty. That is the wheel's space.
- Next to the wheel's space, on its left and on its right, from one block below to one block above, put nothing solid. Only air or water may be there.
- Then give it water in one of two ways:
  - **Falling water on one side:** water beside the lower block of the wheel's space and in the block under that. On the other side, air beside both blocks of the wheel's space.
  - **Water underneath:** three water blocks in a row, one level below the wheel's space: one right under the lower block of the wheel's space, and one more on each side of that water block, at the same height.
- Still water and flowing water both count.

### Windmill

- Build a flat wall of Windmill Blades, one block thick and standing upright. Fill it completely, with no gaps.
- The wall must be a square with an odd side: 5 x 5, 7 x 7, 9 x 9 and so on. A bigger wall gives more torque. A single blade or a smaller wall gives nothing.
- Put the Windmill Controller directly against the **centre** blade, on either flat side of the wall. Stand facing the wall, sneak and right-click the centre blade. The controller's back touches the blade and its front faces you.
- Run your shafts from the controller's front.

## Shafts

- **Light Torque Shaft:** two Wooden Torque Shafts above a Wooden Gear Set, in one column.
- The **Medium Torque Shaft** and the **Heavy Torque Shaft** use the same shape. The Medium one takes Iron Torque Shafts and an Iron Gear Set. The Heavy one takes Steel Torque Shafts and a Steel Gear Set.
- **A shaft carries torque one way:** in at its back, out at its front. The line must point from the generator to the worksite, each shaft's front against the next one's back.
- **So a line of shafts runs straight:** it cannot turn a corner or go up or down. To turn or change height, use a Torque Junction (below).
- A worksite takes torque on any face.
- **Light Torque Junction:** Wooden Torque Shafts above, below, left and right of a Wooden Gear Set. It takes torque in on any of its other five faces and gives it out of its front only. Place it like a shaft, with its front pointing the new way.
- **Light Torque Distributor:** a Wooden Torque Shaft top middle and bottom middle, three Wooden Gear Sets across the middle. It takes torque in at its back only and gives it out of all its other five faces, so one line can feed several worksites.
- The Medium and Heavy Junction and Distributor use the same shapes with Iron or Steel Torque Shafts and Gear Sets.

### How to lay a line that works

A line of shafts is one straight, level run. The steps below are for a worksite straight out from the generator's front, at the same height. For anything else, put a Torque Junction where the line has to turn.

A shaft's front points the way you are looking when you place it. So build the line **backwards**, starting at the worksite, and always look toward the worksite.

1. Stand where the line will come from and face the worksite.
2. Hold the shaft, sneak, and right-click the side of the worksite that faces you. The new shaft points into the worksite. Sneak, or the click opens the worksite's screen instead.
3. Step back. Still facing the worksite, sneak and right-click the side of that shaft that faces you. The next shaft points into the first one.
4. Repeat until the line reaches the generator's spot.
5. **Stirling or Hand Cranked:** place it last, the same way. Sneak, face the worksite, and right-click the side of the last shaft that faces you. Its front then points into the line.
6. **Waterwheel or Windmill:** place the generator first, as its own section says. Its front faces you when you place it, so stand between its spot and the worksite. Then lay the line from the worksite back to it. A windmill controller sits high up, so its line usually needs a Torque Junction to come down. For the last shaft, stand beside the line, two or three blocks back from the generator, and look past the line at the generator's front. Sneak and right-click the generator's front. The shaft goes into the gap and points the way you looked, into the generator. Turn it around with the hammer in rotate mode: sneak and right-click the shaft's top two times. Each click turns it a quarter turn to the right, seen from above. If it pointed sideways at first, keep clicking its top until its front points away from the generator.

- Click the sides of blocks, not their tops. A shaft placed on a top face points down into that block. A shaft placed on a bottom face points up into it.
- A column of shafts built by clicking the worksite's top, then each new shaft's top, points down into the worksite. It gets torque only from a Torque Junction on top of it, placed by clicking the top shaft's top and fed from the side.
- If a shaft points the wrong way, turn it with a hammer.
- To check a shaft, right-click it with an empty hand. A chat line shows the torque it holds and what goes in and out. If all of it stays at 0 while the generator runs, the shaft points the wrong way.

## The hammer turns blocks

- **Wooden Hammer:** plank, stick, plank across the top, then two sticks below the middle stick.
- Press **Z** with the hammer in hand to switch between "Use Item to Rotate blocks" and "Use Item to Work at Worksite".
- In rotate mode, right-click a block to turn it a quarter turn. On a Stirling Generator you must sneak while you click, or the click opens its screen. Sneaking works on every block, so sneak and right-click is the safe habit.
  - **A generator or a flywheel controller** turns only when you click its top or bottom face.
  - **A shaft** turns around the face you click, like a wheel on that face. Clicking its front or its back does nothing. To turn a shaft left or right, click its top. To tip it up or down, click one of its sides.

## Flywheels store torque

- A **Light Flywheel Energy Storage** is glass panes in the four corners and planks in the rest. A **Light Flywheel Controller** is planks with a Wooden Gear Set top middle and bottom middle.
- Stack storage blocks as one column, or as a 3 x 3 block of columns, and put the controller on top. Each light storage block holds 9600 (medium 14400, heavy 24000).
- The controller takes torque in at its back and gives it out at its front, like a shaft. Its front points the way you looked when you placed it.

---
Back to [[Home]]
