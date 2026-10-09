# Using Dazed Core

Dazed Core is a library. A mod built on it gets heavy parts, a power registry, building resolution and the Building Picker, synced tables, notes, a request layer with rate limits, mod detection, schema migration, sandbox presets, a shared options page, a shared Error Magnifier report and a tab in the in-game guide.

Everything lives in the global table `DazedCore`. Every function is listed on the [API reference](API-reference).

## 1. Require it

In your `mod.info`:

```
require=DazedCore
```

That makes the game load Core before your mod.

## 2. Boot it

At the top of a shared Lua file:

```lua
require "DazedCore/DC_Boot"
```

`DC_Boot` loads every shared module (Util, Preset, Sync, Note, Heavy, Power, Migrate, Reach, Buildings, Climate, Detect, Net). The client modules (Picker, Options, Report, Guide) are client files; require them by path from your client code, for example `require "DazedCore/DC_Picker"`.

## 3. Register

Tell Core your mod is here. It shows in the `DazedCore: ready -- ...` console line:

```lua
DazedCore.Boot.register("DazedPlumbing", "0.10.0")
```

Then register what you use. For example:

```lua
require "DazedCore/DC_Boot"
DazedCore.Boot.register("DazedPlumbing", "0.10.0")
DazedCore.Heavy.register("Base.Dazed")                 -- my heavy items come apart
DazedCore.Sync.track("DazedPlumbNet")                  -- keep this global table in step
DazedCore.Power.registerLoad({ id = "dazed_pump", kind = "waterpump", match = isPump, watts = watts, working = working })
DazedCore.Note.limited(character, "IGUI_DazedPlumb_XLOutdoors")
```

## Common jobs

**Big items come apart.** `DazedCore.Heavy.register("Base.MyPrefix")`. Every item whose full type starts with the prefix and weighs over 30 kg is carried as parts. See [Heavy](API-reference#heavy).

**A machine that needs power.** Register a load with `DazedCore.Power.registerLoad`. A power mod bills it when wired; otherwise it runs from a powered square, like a vanilla appliance. Ask `DazedCore.Power.isPowered(obj)` before running it. See [Power](API-reference#power).

**A mod that makes power.** Register a provider with `DazedCore.Power.registerProvider`. See [Power](API-reference#power).

**Change the world from a right-click.** Register a server handler with `DazedCore.Net.on`, and send with `DazedCore.Net.send`. In single player the handler runs at once. Re-check everything in the handler. See [Net](API-reference#net).

```lua
local N = DazedCore.Net
N.on("MyMod", "fill", function(player, args)
    if not N.near(player, args.x, args.y, args.z, 3) then return end
    -- check again, then change the world
end, 500)                                              -- at most one request per player every 500 ms

-- client, from a context menu
N.send(playerObj, "MyMod", "fill", { x = x, y = y, z = z })
```

**Tell a player why not.** `DazedCore.Note.say(character, key, args, warn)` from either side, or `DazedCore.Note.limited` for a refusal the cursor asks every frame. See [Note](API-reference#note).

**A table every player needs.** Keep it in global ModData, `DazedCore.Sync.track(key)` it, and call `DazedCore.Sync.touch(key)` after a change on the authority. See [Sync](API-reference#sync).

**Sandbox presets.** Register `{ easy, standard, realistic, hardcore }` values per option, and read options through `DazedCore.Util.sandbox`:

```lua
DazedCore.Preset.register("MyMod", { Rate = { 150, 100, 80, 60 }, Hard = { false, false, true, true } })
local rate = DazedCore.Util.sandbox("MyMod", "Rate", 100)
```

**Wire buildings.** Open the Building Picker with a spec. See [Picker spec](API-reference#picker-spec).

**A player preference.** `DazedCore.Options.tick("MyMod", "Thing", "IGUI_MyMod_Thing", true, "IGUI_MyMod_ThingTip")` at client file load, and `DazedCore.Options.on("MyMod", "Thing")` to read it. See [Options](API-reference#options).

**Bug reports.** `DazedCore.Report.add("MyMod", fn)` on the client. `fn` returns a table and runs only when the player presses Copy in Error Magnifier. See [Report](API-reference#report).

**A guide tab.** `DazedCore.Guide.add({ id, titleKey, present = fn, pages = { ... } })` with pages in your translation files. See [Guide](API-reference#guide).

**Step aside for another mod.** `DazedCore.Detect.yieldTo("MyMod.Feature", { "OtherModID" })`, then `if DazedCore.Detect.yields("MyMod.Feature") then return end`. See [Detect](API-reference#detect).

## Rules of the road

- **The authority acts, clients ask.** Check `DazedCore.Sync.authority()` before changing the world. Never trust a client's arguments.
- **Strings, not tables, on parts.** A placed object's ModData is copied onto the item when it's picked up, and that copy drops every table-valued field. Store footprints and targets with the string codecs (`DazedCore.Reach.encodeRects`, `DazedCore.Buildings.encodeTargets`).
- **Save data is untrusted.** The decoders drop anything malformed instead of failing.
- **Version your saved tables** with `DazedCore.Migrate`, so a later release can change what it stores.

## Tests

Core ships a stand-in for the game engine, `tools/tests/engine_stub.lua`, that the other Dazed mods' tests use too. See [Tools and tests](Tools-and-tests).
