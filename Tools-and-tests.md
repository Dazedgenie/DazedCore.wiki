# Tools and tests

Everything here is in the mod's `tools/` folder. None of it runs in the game.

## Headless tests

`tools/tests/run_all.sh` runs every check against the mod's Lua with any Lua 5.3 or later on PATH as `lua` (`luatex --luaonly` works too).

```
sh DazedCore/tools/tests/run_all.sh
```

| Test | What it checks |
|---|---|
| `syntax_check.lua` | Compiles every Lua file without running it |
| `heavy_test.lua` | Heavy parts: splitting, the all-parts rule, consuming a set on placing, both engine argument orders, and upgrading a version-1 copy left by an older mod |
| `core_test.lua` | The small modules: Util text, Sync, Note, the Power registry, Migrate |
| `buildings_test.lua` | Reach footprints, the Buildings codec, the reach test and the map-building resolver against a stand-in metagrid |
| `preset_test.lua` | The sandbox preset switch |
| `climate_test.lua` | The shared climate lookup |
| `net_test.lua` | Detect (mod lookup, yield cache) and Net (local dispatch, rate limit, client path, `near`) |
| `picker_test.lua` | The Building Picker's hover: a still cursor sees a new served list, and the recheck timer |

`engine_stub.lua` is a small stand-in for the game engine: a grid of squares holding objects, ModData, events and enough of the item and timed-action API to run the mods' Lua. It also removes `next`, which the game's Lua (Kahlua) doesn't have, so a use of it fails in the tests too. The other Dazed mods' tests use it as well.

## Translation kit

`tools/translation_kit.py start|check`. See [Translating](Translating).

## pzformat

`tools/pzformat` reads and writes the game's own file formats:

- `packfile.py`: `.pack` texture packs.
- `tiledef.py`: `.tiles` tile definitions. It round-trips the game's own files byte for byte.

From pz-sprite-forge, MIT licence (`LICENSE-pz-sprite-forge` in the folder).

## Blender render rig

`tools/blender/pz_sprite_forge.py` is the rig the Dazed mods' sprites are rendered with. It's a Blender add-on (Blender 4.2 or later) that builds a camera and lights whose projection and lighting are measured from the game's own tiles, then batch-renders a model into aligned tile cells ready to pack. In Blender it's in the 3D View sidebar (N), **PZ Forge** tab.

From pz-sprite-forge, MIT licence (`LICENSE-pz-sprite-forge` in the folder).

## Packing art

- `pack_art.py` drops rendered cells (128x256, or 2x renders at 256x512, named by sprite index) into a texture pack, trimming each cell and shelf-packing the page again.
- `pack_tiles.py check` checks that the tile definitions, the pack and the Lua agree; `pack_tiles.py grow --rows N` adds rows for new sprites without moving existing ones. Saved worlds remember sprite names, so never renumber.

Both scripts point at Dazed Plumbing's sheet (`dazedplumbing.pack`, `dazedplumbing_tiles.tiles`). Change the paths at the top to use them on another mod.

## Requirements

Python 3 with Pillow for the Python tools, Blender 4.2 or later for the rig, Lua 5.3 or later for the tests.
