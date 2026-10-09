# API reference

Dazed Core 1.4.1. Every module hangs off the global `DazedCore`. `DazedCore.VERSION` is `"1.4.1"`.

Shared modules load with `require "DazedCore/DC_Boot"`. Client modules (Picker, Options, Report, Guide) are under `client/DazedCore/`.

| Module | File | Side |
|---|---|---|
| [Boot](#boot) | `DC_Boot` | shared |
| [Heavy](#heavy) | `DC_HeavyParts` | shared |
| [Power](#power) | `DC_Power` | shared |
| [Buildings](#buildings) | `DC_Buildings` | shared |
| [Reach](#reach) | `DC_Reach` | shared |
| [Picker](#picker) | `DC_Picker` | client |
| [Sync](#sync) | `DC_Sync` | shared |
| [Note](#note) | `DC_Note`, `DC_NoteClient` | shared, client |
| [Migrate](#migrate) | `DC_Migrate` | shared |
| [Detect](#detect) | `DC_Detect` | shared |
| [Net](#net) | `DC_Net` | shared |
| [Options](#options) | `DC_Options` | client |
| [Report](#report) | `DC_Report` | client |
| [Guide](#guide) | `DC_Guide` | client |
| [Util](#util) | `DC_Util` | shared |
| [Preset](#preset) | `DC_Preset` | shared |
| [Climate](#climate) | `DC_Climate` | shared |

---

## Boot

`DazedCore.Boot`. Loads every shared module and prints the ready line on `OnGameStart` (and `OnServerStarted`).

| Function | What it does |
|---|---|
| `register(id, version)` | Says a mod is here, for the ready line. `version` defaults to `"?"` |
| `summary()` | The ready line: `DazedCore: ready -- <VERSION>, heavy parts v<n>, <n> power providers, <n> loads, mods: <id version, ...>` (`none` when empty) |

`Boot.mods` holds `id -> version`.

---

## Heavy

`DazedCore.Heavy`, also the global `DazedHeavy`. Anything over `LIMIT` kg is carried as parts named "Name (i/n)"; placing needs every part.

The file carries `VERSION = 3`. If a copy of the same or a newer version is already loaded, it is used as is; an older copy (version 1, as Plumbing 0.9 and Dazed Power 0.9 shipped) is upgraded in place.

| Field | Value |
|---|---|
| `VERSION` | `3` |
| `LIMIT` | `30`, the most one part may weigh in kg |
| `KEY` | `"dazedParts"`, the item ModData field: `{ i = this part, n = how many }` |
| `COMPLETE_TTL_MS` | `250` |
| `prefixes` | registered prefixes, `prefix -> true` |

| Function | What it does |
|---|---|
| `register(prefix)` | Names item types a mod owns (a prefix such as `"Base.Dazed"`). Only those are ever split |
| `count(weight)` | How many parts a whole item of this weight comes in; 1 means carried whole |
| `partsOf(item)` | The item's `{ i, n }`, or nil when it isn't a part |
| `split(item, inv)` | Authority. Splits one whole owned item in `inv` into parts. The parts copy its ModData and condition. Returns true when split |
| `splitAll(character)` | Splits every whole owned item the character carries, bags included |
| `gather(character, fullType, n)` | The parts of an `n`-part set of `fullType` the character has: `{ [i] = item }` |
| `complete(character, item)` | Has the character every part of this item's set? True for an item that isn't a part |
| `completeCached(character, item)` | `complete` for the per-frame cursor check: the answer is kept up to `COMPLETE_TTL_MS` unless the main inventory changes size |
| `consume(character, item)` | Placing: removes the other parts and leaves `item` whole |
| `say(msg)` | Prints `DazedCore: <msg>`, the same message at most once every 5 seconds |

Core wraps the game's moveable pick-up and placing:

- After a pick-up the authority splits at once.
- `canPlaceMoveableInternal` refuses a part whose set isn't complete and logs `can't place <type>: not every part is on you`.
- `placeMoveableInternal` consumes the set before placing.
- A 2x2 furniture lookup for "Name (1/1)" is answered by the first part of a complete set.
- Both engine argument orders are handled: up to 42.20 the place calls get `(square, item, ...)`, from 42.21 the character comes first.
- A sweep every ten game minutes splits whatever reached an inventory whole, for every player (online players on a server).

---

## Power

`DazedCore.Power`. The registry the Dazed mods talk through. A mod that makes power registers a **provider**; a mod with a machine that needs power registers a **load**. They never name each other.

| Function | What it does |
|---|---|
| `registerProvider(p)` | `p = { id = "...", isPowered = function(obj) }`. `isPowered` answers true when it feeds that object by wire, nil when the object is none of its business. Returns `p`, or nil when malformed |
| `registerLoad(l)` | See the load fields below. Returns `l`, or nil when malformed |
| `loadOf(obj)` | The load record for an object, or nil. Loads are tried in registration order. The record is the registered table itself: read it, never change it |
| `wired(obj)` | Does any provider feed this object by wire? The square is not asked |
| `isPowered(obj)` | Wired, or the object's square has electricity (town grid or a generator) |
| `rated(obj, l)` | Rated watts of a registered load, or 0. `l` is optional |
| `draw(obj, l)` | Watts drawn right now: the rating while `working`, else 0 |
| `clearNameMemo()` | Forgets every remembered `byName` verdict |

Load fields:

| Field | |
|---|---|
| `id` | Required, string |
| `match(obj)` | Required. Is this object the machine? |
| `kind` | Names the LOADS-page label `IGUI_DazedPower_Load_<kind>`. Defaults to `id` |
| `watts(obj)` | Rated watts |
| `working(obj)` | Is it running right now? |
| `items` | The item types it is placed from |
| `prefix` | Optional. Sprite names must start with it; tested before `match` |
| `matchName(spriteName)` | Optional. Tested before `match` |
| `byName` | Optional. `true` says `match` depends on the sprite name alone, so its verdict is remembered per sprite name (up to `NAME_MEMO_MAX = 2048` names per load) |

`providers`, `loads` and `order` (load ids in registration order) are readable. `legacyHook` holds an older add-on's single hook, if one set it.

---

## Buildings

`DazedCore.Buildings`. Which squares a building is. Adapted from Off-Grid: Solar Power by cakcan (see [Credits and licence](Credits-and-licence)).

A **target** is a map building or a player-built structure:

```
{ k = "b", x, y, z, id, def }    map building: seed square, key, BuildingDef
{ k = "s", x, y, z, id, fp }     player-built structure: seed square, key, footprint
```

**Map buildings** are the metagrid's predefined BuildingDefs. A procedural basement is its own BuildingDef under the house; a basement answers for the house above it, and a house's footprint includes its basements and the wall shell on the south and east sides (one square outside the room rects).

**Player-built structures** are read from region data (IsoWorldRegions), which a dedicated server computes, saves and sends to clients, so every side agrees. A structure is the enclosed, at-least-half-roofed regions reached from the clicked square, through neighbours and stacked floors. It never includes a square of a map room. Region data covers levels 0 to 31 only.

| Function | What it does |
|---|---|
| `predefinedRoomAt(x, y, z)` | The map room at a square, or nil. A user-defined room is never a map room |
| `defAt(x, y, z)` | The map BuildingDef whose room the square is in, or nil |
| `defKey(def)` | The building's key and seed square: `key, x, y, z`. The key is the lowest ground-floor rect origin plus the ground-floor area (`"x,y:area"`); a def with no ground floor is keyed on its lowest level |
| `defFootprint(def)` | Every square of a map building: rooms on every level, its basements and the south and east wall shell |
| `nearestDef(px, py, pz, r, v)` | The nearest map building with a room square within `r` and on a level the band `v` lights. Returns `def, squaredDistance`, or nil |
| `structureAt(x, y, z)` | The player-built structure's footprint, or `nil, why`: `"map"` (a map room, pick the building), `"none"` (no region data), `"open"` (not enclosed or not half roofed), `"big"` (over `Reach.MAX_STRUCTURE` squares) |
| `targetAt(x, y, z)` | What a click picks: the map building whose room it is, else the structure it stands in, else the map building whose wall row it is. Returns the target, or `nil, why` |
| `defaultTarget(px, py, pz, r, v)` | What "wire up the building" means for a part: the map building it stands in, else the nearest map building it reaches, else the structure it stands in. A structure against a map building is never the default |
| `resolve(k, x, y, z)` | Re-reads a stored target from its seed square. Returns the target, or `nil, why` (`"gone"` or a `structureAt` reason) |
| `footprintOf(t)` | A target's footprint (worked out once and kept on the target) |
| `reaches(fp, px, py, pz, r, v)` | Does a part at `px, py, pz` with reach `r` and band `v` reach any square of the footprint? |
| `encodeTargets(list)` | Targets as one string: `"b@104,103,0@100,100:88;s@103,111,0@100,109,0:42"` (kind @ seed square @ id) |
| `decodeTargets(str)` | The reverse. Malformed entries are dropped |

`ROOFED = 0.5` is the engine's own threshold for a region to count as a room.

---

## Reach

`DazedCore.Reach`. Pure arithmetic of reach, footprints, shapes and codecs. No engine calls. Adapted from Off-Grid: Solar Power by cakcan.

| Constant | Value |
|---|---|
| `CHUNK` | `8` |
| `ZMIN`, `ZMAX` | `-32`, `31` |
| `MAX_STRUCTURE` | `4096`, the most squares one player-built structure may bring in |
| `MAX_WIRED` | `60000`, the most a whole system may wire |
| `PLAN_WORK` | `400000`, the check budget for `planRelays` |

**Basics**

| Function | What it does |
|---|---|
| `chunkOf(x, y)` | Chunk coordinates `kx, ky` |
| `sqKey(x, y)`, `sqXY(k)` | A square as one number, and back |
| `band(z, v)` | The levels `lo, hi` a registration at `z` with vertical range `v` lights, clamped to `ZMIN..ZMAX` |
| `circleChunks(x, y, r)` | Every chunk a circle's bounding box touches, as `{ kx, ky }`, ordered by kx then ky |
| `sort(list, less)` | A stable merge sort (Kahlua's `table.sort` overflows on a few thousand entries) |

**Footprints**: `{ levels = { [z] = { [sqKey] = true } }, count = n }`

| Function | What it does |
|---|---|
| `fpNew()` | An empty footprint |
| `fpAdd(fp, x, y, z)`, `fpHas(fp, x, y, z)`, `fpCount(fp)` | Add, test, count |
| `fpMerge(into, other)` | Adds every square of `other` |
| `fpLevels(fp)` | The levels, ascending |
| `fpBounds(fp)` | `x0, y0, x1, y1, z0, z1`, or nil when empty |
| `rectsOf(fp)` | The footprint as rects `{ x, y, w, h, z }`. Deterministic, so the same footprint always encodes to the same string |
| `fpOfRects(rects, into)` | A footprint from rects, optionally added to `into` |

**Codecs**: strings, because table fields on a part's ModData are dropped when it's picked up.

| Function | Format |
|---|---|
| `encodeRects(rects)`, `decodeRects(str)` | `"x,y,w,h,z;..."`. Decoding drops malformed entries and rects over 2000 wide or high |
| `encodePositions(list)`, `decodePositions(str)` | `"x,y,z;..."` |

**Planning and shapes**

| Function | What it does |
|---|---|
| `planRelays(fp, r, v, avoid)` | Where the own-chunk relays go to light a footprint. `avoid(x, y, z)` refuses a host square. Returns `relays, uncovered, checks` |
| `circleShape(x, y, z, r, v)` | A generator's circle: the cylinder a position registered on every chunk it touches lights |
| `relayShape(x, y, z, r, v)` | An own-chunk relay: its circle clipped to its own chunk |
| `contains(s, x, y, z)` | Is the square inside the shape? |
| `rowSpan(s, y)` | The inclusive columns `xa, xb` of one row of a shape, or nil |
| `chunksOf(s)` | The chunks a shape can light |
| `chunkIndex(shapes)` | Chunk key `"kx,ky"` to the ascending indices of the shapes touching it |
| `owner(shapes, ix, i, x, y, z)` | Is shape `i` the first shape containing the square? A square two shapes share belongs to the first, for billing |
| `ownerIn(shapes, list, i, x, y, z, inside)` | `owner` for a caller already holding the chunk's list from `chunkIndex`. `inside = true` skips the containment check |

---

## Picker

`DazedCore.Picker`, client. The Building Picker window and overlay. Adapted from Off-Grid: Solar Power by cakcan. The calling mod hands it a spec; the picker owns the drawing, the hover and the window. A click goes to the spec's `pick`, which should send it to the authority: the client never writes a part's ModData.

| Function | What it does |
|---|---|
| `open(playerObj, part, spec)` | Opens the picker on `part` for the player. Closes that player's previous picker first. Returns the state, or nil when `spec.served` or `spec.pick` is missing or the part has no square |
| `close(pn)`, `closeAll()` | Closes one player's picker, or all |
| `stateFor(playerObj)`, `isOpen(playerObj)` | The player's open state, or whether one is open |
| `mouseSquare(pn, z)` | The square `x, y` under the mouse on floor `z` |
| `served(st)` | The spec's served list with footprints decoded, cached until `textVersion` changes |

`K.HOVER_RECHECK_MS = 1000`: a still cursor's hover is looked at again every second.

The state `st` passed to every spec function holds `part`, `spec`, `x, y, z` (the part's square), `player` and `pn`.

The picker closes on **Done**, **Escape**, the player dying or walking more than reach + 2 squares away, or the part leaving the world.

### Picker spec

Every field but `served` and `pick` is optional.

| Field | |
|---|---|
| `range(st)` | Returns `r, v`: reach in squares and floors. Default `20, 3` |
| `served(st)` | Required. Returns what the part serves now, decoded from its data: a list of `{ k, x, y, z, id, rects }`, with `rects` as `Reach.decodeRects` gives them |
| `status(st, t, fp)` | Returns `"wired"` (already served by this system), `"taken"` (served by another) or nil |
| `lock(st)` | Returns a translation key saying why this player may not change it, or nil. A locked click shows that text above the player's head, and **Remove all** is disabled with it as the tooltip |
| `pick(st, sx, sy, sz)` | Required. The click, to send to the authority |
| `clear(st)` | **Remove all**, to send to the authority. Without it the button stays disabled |
| `single` | `true`: one building at most; a click on another replaces it, and the count line reads "Connected building: {1} of 1" |
| `title`, `help`, `legend`, `clear`, `clearTip`, `done`, `building`, `structure` | Translation keys replacing the defaults (`IGUI_DazedCore_Pick*`, `Tooltip_DazedCore_PickClear`) |
| `textVersion(st)` | Any value; when it changes, the served list is decoded again |

Hover colours: served by this part (blue, a click removes it), `"wired"` (green), `"taken"` or out of reach (red), otherwise yellow (a click adds it).

Decode stored targets with `Buildings.decodeTargets` and footprints with `Reach.decodeRects`.

---

## Sync

`DazedCore.Sync`. Who is in charge, and keeping clients in step. The **authority** is single player or the server; a client never writes the world.

| Function | What it does |
|---|---|
| `isClient()` | A client of someone else's world. Single player and a server are not |
| `authority()` | May this machine change the world? (`not isClient()`) |
| `track(key)` | Keeps a global ModData tag in step. A client asks for it at once, on game start and on connect |
| `touch(key, now)` | A synced table changed. Bumps `version` and `versions[key]`; the authority sends it at the next flush, or at once with `now` |
| `versionOf(key)` | Changes this side has seen to one table; 0 before the first |
| `flush()` | Sends every changed table to the clients. Runs every game minute |

`version` goes up on every change seen on this side, so a cache keyed on it knows when to rebuild. A table arriving on the authority is never adopted.

---

## Note

`DazedCore.Note`. A short line above a player's head. On a server the translation **key** travels and the client translates it (`DC_NoteClient`); single player shows it at once.

| Function | What it does |
|---|---|
| `say(character, key, args, warn)` | Shows the translated key with `{1}`... filled from `args`, in the warning colour if `warn` |
| `limited(character, key, args, warn)` | The same, at most once every `EVERY_MS` (3000) per player. For refusals the cursor asks every frame |

`MODULE = "DazedCore"`; the server command is `note`.

---

## Migrate

`DazedCore.Migrate`. Schema versions on saved ModData. The version lives in the field `KEY = "_v"`.

| Function | What it does |
|---|---|
| `stamp(t, version)` | Marks a table as written by `version`, when it has no version or an older one. Returns `t` |
| `versionOf(t)` | The table's version, 0 when none |
| `upgrade(t, latest, steps)` | Brings `t` up to `latest`. `steps[n]` turns version n-1 data into version n and may return a replacement table; a failing step is skipped. Returns `t, changed` |

---

## Detect

`DazedCore.Detect`. Which mods are loaded, so a feature can step aside. A leading backslash in a Build 42 server mod list is ignored.

| Function | What it does |
|---|---|
| `isActive(id)` | Is this mod ID loaded? |
| `firstActive(ids)` | The first loaded mod from a list, or nil |
| `yieldTo(feature, ids)` | Registers a feature with the mod IDs that already do it: `yieldTo("DazedEssentials.Pry", { "BB_CommonSense", "BB_BreakingIn" })` |
| `yields(feature)` | Should the feature stay off? Cached; prints `DazedCore: <feature> yields to <id>` once |
| `reset()` | Forgets cached answers |

---

## Net

`DazedCore.Net`. Client asks, authority acts. Handlers must re-check everything: a client's arguments are a request, never a fact.

| Function | What it does |
|---|---|
| `on(module, command, fn, every)` | Registers a server handler `fn(player, args)`. `every` (ms) drops repeats from one player faster than that |
| `send(player, module, command, args)` | Asks the authority. On a client it travels as a client command; in single player or on the server the handler runs at once |
| `onClient(module, command, fn)` | Registers a client handler `fn(args, player)` for a `reply`. `player` is the local player replied to, split screen included; nil only when it can't be told, so fall back to `getPlayer()` |
| `reply(player, module, command, args)` | Answers one player: a server command on a server, the client handler at once in single player. The caller's `args` table is never changed |
| `near(player, x, y, z, max)` | Server-side check that the player is within `max` tiles (default 2) of `x, y`, on the same floor when `z` is given |

A handler runs in a guard: an error prints `DazedCore: <module>.<command> failed: <error>` and never breaks the event. A networked reply carries its target's online ID in the field `TO = "_dcTo"`, stripped before the client handler runs.

---

## Options

`DazedCore.Options`, client. One **Dazed Core** page in the Mods options tab that every Dazed mod adds tick boxes to. Player preferences only; world rules are sandbox options. Register at file load: the game builds its Mods page when the main screen is made.

The page's internal ID is `ID = "DazedUtilities"`, kept from before 1.4.1 so saved tick boxes carry over.

| Function | What it does |
|---|---|
| `page()` | The shared page, made on first use; nil when the engine has no ModOptions |
| `tick(mod, id, labelKey, default, tipKey, onApply)` | Adds a tick box with the option ID `<mod>_<id>`. `onApply(value)` runs when it's applied. Returns the option, or nil |
| `on(mod, id)` | The tick box's value: true unless the option exists and is unticked |

---

## Report

`DazedCore.Report`, client. One Error Magnifier report, **Dazed Core**, with a section per mod. Attached on `OnGameStart`, only when Error Magnifier (`errorMagnifier`) is active.

| Function | What it does |
|---|---|
| `add(id, fn)` | Adds a section. `fn` returns a table and runs only when the player presses Copy |
| `build()` | The report: `{ coreVersion, multiplayer, [id] = section }`. A failing section reads `report failed: <error>` |
| `magnifierActive()`, `attach()` | Used by Core itself |

---

## Guide

`DazedCore.Guide`, client. The Dazed Mod Suite Guide window and its sidebar button.

| Function | What it does |
|---|---|
| `add(book)` | Adds a tab: `{ id, titleKey, present = function, pages = { page ids } }`. A book with an `id` already added is ignored. The tab shows while `present()` is true |
| `toggle()` | Opens the guide, or closes it when open |

A page `<id>` reads its text from `IGUI_DazedGuide_<id>_Title` and `IGUI_DazedGuide_<id>_Text`; a page with no title is left out. The button is shown for player 0 and follows the Core tick box `DazedCore_GuideButton`.

---

## Util

`DazedCore.Util`. Small helpers.

| Function | What it does |
|---|---|
| `try(obj, method, ...)` | Calls a method on an engine object; a missing method or an engine error answers nil |
| `prop(obj, key)` | A tile property's value from the object or its sprite, or nil |
| `propIs(obj, key)` | Does the object or its sprite carry a tile flag? |
| `memo1(fn, max)` | Remembers a one-argument lookup by its argument, up to `max` (default 1024) answers. Returns the remembering function and a `clear()`. Only for answers that never change |
| `txt(key, ...)` | Translated text with `{1}`, `{2}`... filled in |
| `txtArgs(key, args)` | The same with the values in a table |
| `count(key, n, ...)` | A counted phrase: uses the key's `One` twin when `n` is 1 ("1 floor", "3 floors") |
| `haloNote(character, text, warn)` | A line above a character's head, in the warning colour if `warn` |
| `worldHours()` | In-game hours since the world began |
| `squareAt(x, y, z)` | The square if its chunk is loaded, else nil |
| `each(list, fn)` | Calls `fn(item)` for each item of a Java list |
| `sandbox(page, name, fallback)` | A sandbox value, through the active [preset](#preset); `fallback` when the page or option is absent |

---

## Preset

`DazedCore.Preset`. Core's one sandbox option, `DazedCore.Preset`, picks Custom, Easy, Standard, Realistic or Hardcore. While a named preset is picked, its values replace what a mod's page says; Custom leaves every option alone.

| Function | What it does |
|---|---|
| `register(page, table)` | A mod registers its page: `{ Option = { easy, standard, realistic, hardcore }, ... }` |
| `current()` | The picked preset, 1 (Custom) to 5 |
| `override(page, name)` | The picked preset's value for one option, or nil when Custom is picked or the preset leaves it alone |

`NAMES = { "custom", "easy", "standard", "realistic", "hardcore" }`. Read options with `Util.sandbox`, or call `override` yourself before reading `SandboxVars`. The values each Dazed mod registers are on [Sandbox presets](Sandbox-presets).

---

## Climate

`DazedCore.Climate`. One place every Dazed mod asks how warm it is. A climate mod (Dazed Climate) registers as the provider; without one the answers come from the game, so no mod needs a climate mod to run.

| Function | What it does |
|---|---|
| `register(provider)` | `{ outdoor = fn() -> °C, at = fn(square) -> °C, forecast = fn(offset) -> { min, max, mean } }` |
| `outdoor()` | The outdoor air temperature in °C |
| `temperatureAt(square)` | The air temperature at a square: its room's when indoors and the provider tracks rooms |
| `forecast(offset)` | Low, high and mean for the day `offset` days from today, or nil without a provider that forecasts |
| `spoilShare(t, curve)` | How fast food spoils at `t` °C compared with a warm room (1). `curve` is optional, in the shape of `SPOIL_CURVE` |

`SPOIL_CURVE = { { -2, 0.05 }, { 0, 0.3 }, { 4, 0.3 }, { 10, 0.7 }, { 15, 1.0 } }`: `{ °C, share }` points, straight lines between, flat past the ends.

For `outdoor` and `temperatureAt`, a provider function that is missing, errors or returns nil falls back to the game's answer. `forecast` has no fallback.
