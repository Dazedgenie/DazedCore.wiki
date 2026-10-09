# Troubleshooting

## Common problems

**A Dazed mod says it needs Dazed Core.**
Enable **Dazed Core** in the mod list. On a server, add `DazedCore` to `Mods=`, before the other Dazed mods. See [Installing and load order](Installing-and-load-order).

**I can't place a machine.**
It's carried as parts and one is missing. Every part of the set must be on you; bags count. Look for a line starting `DazedCore: can't place` in console.txt. See [Heavy parts](Heavy-parts).

**My machine is still whole and too heavy.**
Whole items that reach your inventory (crafted, looted, from an older save) come apart within ten in-game minutes. Wait a moment.

**The Place cursor shows only a white box for a Dazed item.**
Core writes one line to console.txt saying what the cursor was looking at. Send it with your bug report.

**A building turns red in the Building Picker.**
It's out of the part's reach, or another part already serves it. Move the part closer, or remove the building from the other part. See [Building Picker](Building-Picker).

**My structure won't turn yellow in the Building Picker.**
A player-built structure has to be enclosed by walls and at least half roofed, and at most 4,096 squares. Finish the walls and roof.

**The Building Picker closed by itself.**
You walked out of the part's reach, or the part was picked up.

**The book button is missing from the sidebar.**
Check Options, **Mods**, **Dazed Core**, **Guide button in the sidebar**. In split screen it's only on the first player's sidebar.

**A tab is missing from the guide.**
Each tab only shows while its mod is enabled. See [The in-game guide](The-in-game-guide).

**My sandbox options are being ignored.**
The **Difficulty preset** on the **Dazed Core** sandbox page is set to something other than Custom. Its values win over the mods' own pages. See [Sandbox presets](Sandbox-presets).

## Console lines

console.txt is in your Zomboid folder (on Windows, `C:\Users\<you>\Zomboid\console.txt`). It's overwritten each time the game starts, so send the one from the session where the problem happened. Lines from Core start with `DazedCore:`.

| Line | Meaning |
|---|---|
| `DazedCore: ready -- 1.4.1, heavy parts v3, <n> power providers, <n> loads, mods: ...` | Core loaded. Printed once when the game (or the server) starts, with the Dazed mods that registered. If it's missing, Core didn't load |
| `DazedCore: can't place <item type>: not every part is on you` | A heavy part was refused because the set isn't complete |
| `DazedCore: place cursor shows nothing for <item type> (<name>): ...` | The Place cursor had a Dazed item selected but found nothing to show. The rest of the line says how many items were in its list, which one it was on, whether the item is in your inventory and its sprite |
| `DazedCore: place cursor: no placeable items found in the main inventory` | The Place cursor found nothing placeable in your main inventory |
| `DazedCore: <module>.<command> failed: <error>` | A request to the server failed inside the mod that handles it. This one is a bug: please report it |
| `DazedCore: <feature> yields to <mod ID>` | A Dazed feature switched itself off because another mod you run already does the same thing. Not an error |

The `can't place` and `place cursor` lines are written at most once every 5 seconds per message, so they don't flood the log.

## The Error Magnifier report

If you run the **Error Magnifier** mod, Dazed Core adds one report, **Dazed Core**, with a section for each Dazed mod that adds one (Dazed Power does). It's only built when you press **Copy**. It includes the Core version and whether the game is multiplayer. Paste it into your bug report.

## Reporting a bug

Post in the Workshop page's **Discussions** tab, or open an issue on GitHub (Dazedgenie/DazedCore, or the repo of the Dazed mod it's about), with:

1. What you did, step by step.
2. What happened, and what you expected.
3. Your game version and the Dazed mods you run.
4. Your **console.txt** from that session.
5. The Error Magnifier report, if you have that mod.

Multiplayer has not been tested on a dedicated server yet, so reports from servers are especially welcome.
