# Sandbox presets

Dazed Core adds one option, on the **Dazed Core** page of the sandbox settings: **Difficulty preset**. It sets the options of every Dazed mod at once. On a server the host sets it.

| Choice | What it does |
|---|---|
| **Custom (use the options below)** | The default. Changes nothing: every mod uses its own page as you set it |
| **Easy** | Replaces the options listed below with the Easy values |
| **Standard** | The same with the Standard values. These are each option's own default |
| **Realistic** | The same with the Realistic values |
| **Hardcore** | The same with the Hardcore values |

While Easy, Standard, Realistic or Hardcore is picked, the preset's value wins over whatever the mod's own page says for the options it covers. The mod's page still shows what you set there; it's just not used. Options a preset doesn't list always keep their own value. Switch back to **Custom** to use your own settings again.

Only mods that register their values with Core follow the preset. Today that's **Dazed Power** and **Dazed Plumbing**. **Dazed Dank** keeps its own page whatever the preset says.

## Dazed Power

On the **Dazed Power** page.

| Option | Easy | Standard | Realistic | Hardcore |
|---|---|---|---|---|
| **Array output (%)** | 150 | 100 | 80 | 60 |
| **Bank capacity (%)** | 150 | 100 | 100 | 75 |
| **Panel weathering (%)** | 50 | 100 | 100 | 150 |
| **Simulate appliance load** | Off | On | On | On |
| **Battery wear (%)** | 0 | 100 | 150 | 250 |
| **1993 panel output** (no tick box; preset only) | Off | Off | On | On |
| **Link radius (tiles)** (a transformer line runs 2.5 times this) | 16 | 12 | 10 | 8 |
| **Transformer loss (W)** | 10 | 25 | 25 | 35 |
| **Tiles per Electric Wire** | 0 (free cables) | 4 | 3 | 2 |
| **Shock when wiring a live system** | Off | On | On | On |
| **Found solar gear (one house in)** | 5 | 15 | 20 | 25 |
| **Lightning strikes (%)** | 50 | 100 | 100 | 160 |
| **Hydrogen from Makeshift banks** | Off | On | On | On |
| **Cold starts** | Off | On | On | On |

Not covered, so always your own setting: **Who may pick up solar parts**.

## Dazed Plumbing

On the **Dazed Plumbing** page.

| Option | Easy | Standard | Realistic | Hardcore |
|---|---|---|---|---|
| **Pipe work needs a pipe wrench** | Off | On | On | On |
| **Water main reach (squares)** | 8 | 6 | 6 | 4 |
| **Water main line rate (litres a minute)** | 40 | 30 | 20 | 15 |

## Changing it mid-game

The preset is read whenever a mod reads one of its options, so a change applies as soon as the new sandbox settings are in force. Some settings only affect things made after the change (for example how often houses get a solar rig, which applies to newly explored ground).
