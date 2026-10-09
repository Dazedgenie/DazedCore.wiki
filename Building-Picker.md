# Building Picker

Some parts serve whole buildings: a Dazed Power transformer or controller, or a Dazed Plumbing **Water Main**. You choose which buildings with the **Building Picker**. Inside a served building the lights and appliances (or the taps and fixtures) work as if the town supply were still on.

The mod that owns the part opens the picker from the part's right-click menu: **Choose buildings...** on a Dazed Power part, **Connect a building...** on a water main.

## The window

A small **Choose buildings** window opens near the top right of the screen:

- **Click a building or a structure you built to add it; click it again to remove it.**
- A list of what the part serves, one line each, for example **Building, 120 squares, 2 floors** or **Your structure, 36 squares, 1 floor**.
- **Served: 3** at the top of the list, or **Connected building: 1 of 1** for a part that serves only one building (the water main). On such a part, clicking another building replaces the one it had.
- **Remove all** disconnects every building the part serves.
- **Done** closes the picker.

## The colours

Every building the part serves is shaded **green** on the floor you're standing on. The building under your cursor is coloured too:

| Colour | Meaning |
|---|---|
| **Green** | Served by this part's system already |
| **Yellow** | A click adds it |
| **Blue** | A click removes it |
| **Red** | Out of reach, or served by another part |

A white ring on the floor shows the edge of the part's reach on that floor. That's what red means by "out of reach".

## What counts as a building

- **Map houses.** Every room on every floor, plus the wall squares along the south and east sides.
- **Basements.** Picking a house picks the basement under it too. Clicking in the basement picks the house above.
- **Player-built structures.** An area you built counts when it's enclosed by walls and at least half roofed. Stacked floors are included. One structure can be at most 4,096 squares.
- **An extension against a map house** is its own pick, separate from the house. Picking the house doesn't include it; click it to add it.

Clicking a wall row on the south or east side of a map house picks that house.

## Reach

A part only serves buildings it reaches: any square of the building has to be within the part's reach in squares, on a floor within its reach in floors. How far that is depends on the mod and its sandbox options. A Dazed Plumbing water main reaches **Water main reach (squares)** (6 by default) and 3 floors up and down. Parts that don't set their own reach use 20 squares and 3 floors.

## Closing the picker

The picker closes when you press **Done** or **Escape**, walk out of the part's reach (plus 2 squares), die, or the part is picked up or destroyed. One picker per player is open at a time.

## On a server

A click is a request. It goes to the server, which checks it and decides; your game never changes a part's data itself. The green you see is what the server stored on the part, so every player sees the same buildings served. The picker works out buildings from data both the server and clients have, so a dedicated server agrees with what you see, player-built structures included. See [Multiplayer](Multiplayer).

If you aren't allowed to change a part, clicking shows the reason above your head and **Remove all** is greyed out with the reason in its tooltip.
