# The Dazed suite

The Dazed suite is a family of Build 42 mods built on Dazed Core. Each one gets a tab in the [in-game guide](The-in-game-guide) while it's enabled.

## Available now

| Mod | Mod ID | What it is | Needs Core? |
|---|---|---|---|
| **Dazed Core** | `DazedCore` | This mod: the shared foundation. Does nothing on its own | |
| **Dazed Power** | `DazedPower` | Solar, wind, steam and gas generators feeding battery banks, with a controller monitor and cabled buildings | Yes |
| **Dazed Plumbing** | `DazedPlumbing` | Tanks, pipes, pumps, wells, rain collection, purifiers and a water main that brings a whole house back to life | Yes, from version 0.10 |
| **Dazed Dank** | `DazedDank` | Realistic cannabis growing: strains, grow rooms, hydro, drying, curing and smoking | No. It runs without Core. With Core 1.3.0 or later loaded, it reads temperatures through Core |

## Coming soon

| Mod | What it is |
|---|---|
| **Dazed Butchery** | Pick a primal from the carcass and trace every cut yourself; hidden grades, field dressing, dry-aging |
| **Dazed Cooking** | Every cut has a best method and a best doneness; cook it right and your survivor feels it |
| **Dazed Climate** | Weather and temperature overhaul. It plugs into Core as the suite's source of temperatures, so the other mods read real room and outdoor temperatures from it. No mod needs it to run |
| **Dazed Essentials** | Quality-of-life tweaks for the whole suite |

## What Core does for each mod

- **Dazed Power** registers its heavy machines as [heavy parts](Heavy-parts), opens the [Building Picker](Building-Picker) from its transformers and controllers, sets its options from the [sandbox preset](Sandbox-presets), adds its tick boxes to the [options page](Options-page) and its section to the Error Magnifier report.
- **Dazed Plumbing** registers its big tanks as heavy parts, uses the Building Picker for the water main, sets its options from the sandbox preset, and tells Core which of its machines need power, so Dazed Power can run them.
- **Dazed Power and Dazed Plumbing** never talk to each other directly. They both talk to Core's power registry, so either works without the other.
