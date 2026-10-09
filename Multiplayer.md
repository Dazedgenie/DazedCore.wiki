# Multiplayer

Dazed Core is written for multiplayer, with a dedicated server in mind. **It has not been tested on a dedicated server yet.** Multiplayer bugs are the ones most wanted: see [Troubleshooting](Troubleshooting#reporting-a-bug).

Everything works the same in single player and on a server.

## Setting up a server

Add Dazed Core with the Dazed mods you run. Mod IDs are case-sensitive, and Core goes first:

```
Mods=DazedCore;DazedPower;DazedPlumbing
WorkshopItems=<Workshop IDs>
```

The host sets the **Difficulty preset** and every other sandbox option. See [Sandbox presets](Sandbox-presets).

## How it works

- **The server is in charge.** In single player your game is the authority; on a server, the server is. Only the authority changes the world. A player's game never writes it.
- **Players ask, the server checks.** Right-click actions and Building Picker clicks are sent as requests. The server checks everything again before it acts; what a player's game sends is a request, never a fact.
- **You have to be there.** A mod can make the server refuse a request from a player who isn't standing near the part, on the same floor. The water main does this.
- **Rate limits.** A mod can set how often one player may send a request. Repeats faster than that are dropped. One player spamming clicks can't flood the server.
- **Refusals show above your head.** When the server refuses something, you see a short line above your character, in your own language: the server sends which message to show, and your game translates it. A refusal the cursor asks about every frame is shown at most once every 3 seconds.
- **Shared data stays in step.** Data a mod keeps for the whole world (for example the water mains and the buildings they serve) is sent to players after it changes, at most a minute later, and asked for when a player joins. A copy sent from a player is never taken by the server.
- **Heavy parts are split by the server.** See [Heavy parts](Heavy-parts).
- **The Building Picker agrees with the server.** It works out buildings from the region data the server saves and sends, so player-built structures resolve the same on a dedicated server as on a client. See [Building Picker](Building-Picker).

## Your own settings

The **Dazed Core** page in the Mods options holds each player's own preferences, like the guide button. They don't affect anyone else. See [Options page](Options-page).

## Bug reports from a server

The Error Magnifier report notes whether it came from a multiplayer game. See [Troubleshooting](Troubleshooting#the-error-magnifier-report).
