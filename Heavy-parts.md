# Heavy parts

Anything a Dazed mod makes that weighs over **30 kg** is carried as parts, the way vanilla carries a bed or shelving. A Workshop Tracking Array comes as **(1/2)** and **(2/2)**. Each part shows its number in its name, for example **Propane Generator (1/2)**.

## How many parts

One part may weigh at most 30 kg. An item is split into as many parts as it takes to stay under that, and each part carries an equal share of the weight:

| Whole weight | Parts |
|---|---|
| up to 30 kg | 1 (carried whole) |
| over 30, up to 60 kg | 2 |
| over 60, up to 90 kg | 3 |

and so on.

## Picking up and placing

- **Picking up** a placed machine splits it at once.
- **Crafted, looted or older items** that reach your inventory whole come apart within ten in-game minutes. Items in your bags count too.
- **Placing** needs every part of the set on you. Bags count. Right-click a part, **Place**, as usual.
- When it lands, the parts go back together into the one machine. The other parts leave your inventory.
- Every part carries the machine's saved state and condition, so nothing is lost while it's in pieces.

Big 2x2 pieces of furniture carried as parts place like any other: the first part of a complete set stands in for the whole item.

## Which items

Only items a Dazed mod registers are ever split. Vanilla items and other mods' items are never touched.

- **Dazed Power**: its generators, engines, windmills and other machines over 30 kg, such as the Workshop Tracking Array.
- **Dazed Plumbing**: its big tanks.

Anything 30 kg or lighter is always carried whole.

## When placing is refused

If a part is missing, the place cursor won't let it go down, and console.txt gets a line like:

```
DazedCore: can't place <item type>: not every part is on you
```

The same message is written at most once every 5 seconds. See [Troubleshooting](Troubleshooting).

## On a server

The server does the splitting, never a client. Picking up splits at once; the ten-minute sweep covers every online player. See [Multiplayer](Multiplayer).
