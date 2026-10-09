# Credits and licence

## Licence

Dazed Core is licensed **CC BY-NC-SA 4.0** (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International). The full text is in `LICENSE` in the mod folder.

## Off-Grid: Solar Power

The building resolver and the Building Picker are adapted from **Off-Grid: Solar Power** (mod ID `OffGrid`, version 3.0.0) by **cakcan**:

- GitHub: https://github.com/turret001/OffGrid
- Steam Workshop: https://steamcommunity.com/sharedfiles/filedetails/?id=3789425624

Off-Grid is licensed CC BY-NC-SA 4.0, so Dazed Core is released under the same licence. `NOTICE.md` in the mod folder lists what changed:

| File in Dazed Core | Taken from | What changed |
|---|---|---|
| `DC_Reach.lua` | `OG_Reach.lua` | Namespace `OffGrid.Reach` to `DazedCore.Reach`; comments reworded. Logic unchanged |
| `DC_Buildings.lua` | `OG_Buildings.lua` | Namespace `OffGrid.Buildings` to `DazedCore.Buildings`; requires `DC_Reach`; comments reworded. Logic unchanged |
| `DC_Picker.lua` | `OG_Picker.lua` | Rewritten to take a spec from the calling mod (reach, served targets, status, lock, pick, clear, text keys) instead of reading Off-Grid's parts directly; window class renamed; `single` mode added; translation keys moved to `IGUI_DazedCore_*`. Drawing, hover resolution and window layout are as in the original |

Everything else in the mod is original work of the Dazed authors.

## pz-sprite-forge

`tools/pzformat` and `tools/blender/pz_sprite_forge.py` are from **pz-sprite-forge**, under the **MIT** licence. Its licence ships in those folders (`LICENSE-pz-sprite-forge`). See [Tools and tests](Tools-and-tests).

## Translations

Translations are credited in each mod's README. See [Translating](Translating).
