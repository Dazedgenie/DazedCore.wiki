# Installing and load order

Dazed Core is for **Build 42 only** (42.0 and later). There is no Build 41 version and there won't be one.

## Single player

1. Subscribe to Dazed Core and the Dazed mods you want.
2. In the mod list, enable **Dazed Core** and the others.

Dazed Power and Dazed Plumbing list Dazed Core as a requirement, so the game asks for it and loads it before them.

## Server

Add Dazed Core to the server's settings with the Dazed mods you run. Mod IDs are case-sensitive. Put Core first:

```
Mods=DazedCore;DazedPower;DazedPlumbing
WorkshopItems=<Workshop IDs>
```

Leave out the mods you don't run. Dazed Dank doesn't need Core, but if you run both, put Core before it too.

The **Difficulty preset** is a sandbox option, so the host sets it. See [Sandbox presets](Sandbox-presets) and [Multiplayer](Multiplayer).

## Load order

Dazed Core loads **before every other Dazed mod**. The mods that need it say `require=DazedCore`, so the game puts it ahead of them for you.

## Adding and removing

- **Adding** Dazed Core to an existing save is safe.
- **Removing** it breaks every Dazed mod that depends on it (Dazed Power, and Dazed Plumbing 0.10 and later). Remove those first, or keep Core.

## Checking it loaded

When a game starts, console.txt gets one line from Core:

```
DazedCore: ready -- 1.4.1, heavy parts v3, <n> power providers, <n> loads, mods: DazedPlumbing 0.16.1, DazedPower 0.7.1
```

The counts and the mod list depend on which mods you run (`mods: none` when no Dazed mod registered). If the line is missing, Core didn't load. See [Troubleshooting](Troubleshooting).
