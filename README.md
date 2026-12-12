# Deadfall

*A finite winter survival run for a solo Rust server.*

A survival overhaul for Rust (Oxide/uMod) that turns a wipe into one finite winter run.

The island is going under snow. Loot does not come back, the scientists who are left do not respawn, the power is off, and each day is colder than the last. Somewhere there is a way off the island, different every wipe, and you have about thirty in-game days to find it, gather what it needs and get out.

It is built for one player on their own server and works with two or three. It is not a PvP plugin.

<!-- lpl:links -->
**[Download v1.0.0](https://github.com/lowpoplabs/Deadfall/releases/latest)** · **Flyer:** [web](https://lowpoplabs.github.io/flyers/Deadfall.html) / [PDF](Deadfall-Flyer.pdf) · **[Changelog](CHANGELOG.md)** · **[Ko-fi](https://ko-fi.com/lowpoplabs)**
<!-- /lpl:links -->

## What it changes the moment it loads

Read this before installing on a world you care about. Everything below is put back when the plugin is unloaded.

- **Loot is finite.** Crates and barrels at monuments, in the train tunnels and in underwater labs do not refill. Roadside barrels and junkpiles slow down and stop coming back around day 20.
- **The power is off.** Recyclers, keycard doors and fuse puzzles are dead unless an aurora is overhead, a recycler has been repaired with a hammer, or a battery has been wired into a fuse box.
- **Only one place trades: Outpost** (or, on a map without one, the place with the most trader machines). Its stock is limited, its prices rise through the run and it shuts in blizzards. Every other vending machine run by the game is closed, and so are vehicle sellers (helicopters, boats, horses) and gambling.
- **Scientists are finite.** About 40 hold the larger monuments. A dead one stays dead. Junkpile scientists are gone.
- **Events are rare.** A few airdrops and cargo ship passes per run, on Deadfall's timetable. No patrol helicopter, no Bradley.
- **The weather is Deadfall's.** Snow, fog and blizzards are scheduled for the whole run, with a forecast on the HUD that is sometimes wrong. Cold deepens every day.
- **The map starts blank** (the game's fog-of-war map) and fills in as you walk.

Install at a wipe. Installing mid-wipe works, but starts a run on a half-looted map.

## Install

1. Copy `Deadfall.cs` into `oxide/plugins`.
2. That is all. It needs no other plugin. A config file is written to `oxide/config/Deadfall.json` on first load.

A run starts by itself when the map wipes, and ends when someone escapes, when the winter kills you after its final day, or when you outlast it. The server keeps running after a run ends; the next run starts with the next wipe.

## A run, from wipe to escape

- **The clock** only runs while someone is online. Day and tier are on the HUD.
- **Dying** does not end the run. You wake from a coma some days later: the fires are out, the food has aged, the weather has moved on. After the final day, dying does end it.
- **Cold** is worse at night, in wind and in storms. A roof helps, four walls help more, a fire helps most. Your sleeping body is safe while you are offline.
- **Leads.** You do not know which of five ways out this island has. Search dead scientists for notes, buy rumours in the trader town (`/rumour`), and listen on aurora nights. Three clues name the exit; more leads say where its parts are. `/leads` opens a page that keeps everything you have been told, with a button to buy the next rumour when you stand among the traders.
- **Parts** sit in red toolboxes at the monuments the leads name. Opening one is enough: a part belongs to the whole team and cannot be lost.
- **The exit.** Fit the parts where the exit is (a green crate, or the tugboat's own engine), give it power on an aurora night or with a battery, and hold out while help comes. A death or a server restart in the middle sends you back to "ready", with nothing lost.

| Exit | How it ends |
|------|-------------|
| Radio Rescue | Transmit from Satellite Dish, reach a pickup a kilometre away, hold it until the helicopter is overhead |
| Last Boat | Repair and fuel a tugboat at Harbor and sail it off the map before the sea freezes on the final day |
| Cargo Ship | Be aboard on the ship's last pass, with a complete transponder, and stay aboard |
| Tunnels | Power the control box of a sealed way out in the train tunnels and hold out while it opens |
| Launch Site | The hardest: more parts, a longer hold-out. Only on the two highest tiers |

## Between wipes

- **Tiers.** First Snow, Hard Frost, Deep Winter, Dead of Winter. Each has less loot, a shorter winter and costlier deaths. A clean escape opens the next.
- **Feats.** Fifteen small perks, earned by playing and kept for good. A run uses two, chosen with `/feats` on your first day.
- **Journal.** `/journal` shows your past runs and badges.
- **Legacy cache.** `/cache` is six slots you can fill at any time. Whatever is in them at the wipe is hidden for you somewhere on the next map. It will not take weapons, ammunition or explosives.

## Clean and custom runs

Deadfall blocks nothing. It labels a run **custom** when something outside its rules is in play, and a custom run earns no feats, badges, tier unlocks or records. The reason is recorded and shown.

A run becomes custom when:

- an admin spawns items or entities, teleports, or uses noclip or god mode;
- a `deadfall.debug` command is used;
- any other plugin is loaded that you have not named in the config's allowed list. A clean run is Deadfall on its own; the list is for admin tools such as a whitelist;
- a setting in the config that changes difficulty is moved off its default. The table under Config says which sections those are.

## Commands

| Players | |
|---------|---|
| `/deadfall` | Opens the menu: leads, feats, journal, badges and the cache. A chat line reminds you of it each time you join |
| `/leads` | The Leads page: every clue and part location you have been told, and the rumour button at the trader hub |
| `/rumour` | Buy the next lead, in the trader town (or at a RustQuests quest shop, if that plugin is loaded; like any other plugin it makes the run custom unless you allow it) |
| `/feats` | Choose this run's two feats |
| `/journal` | Past runs and badges |
| `/cache` | Your legacy cache (also the Cache button on the panel) |

| Admins (console) | |
|------------------|---|
| `deadfall.status` | Everything about the run, and any plugin working against it |
| `deadfall.selftest` | Checks the plugin's own state; writes a report to `oxide/data/Deadfall` |
| `deadfall.journal` | Every run and player record as text |
| `deadfall.debug.*` | Test commands (advance the clock, force weather, stage scenes). Each makes the run custom |

## Config

Every key in `oxide/config/Deadfall.json` is a sentence that says what it does, and for numbers what the default is. The sections:

| Section | What is in it | Changing it |
|---------|---------------|-------------|
| Run | Tier, days per tier, what a death costs | Custom if the days or death costs change, or the tier is set above what has been unlocked |
| Climate | Which climates can be rolled, forecast accuracy, how hard the cold bites | Custom |
| Scarcity | Finite loot, power, the trader hub, airdrops and cargo passes | Custom |
| Inhabitants | How many scientists, notes on bodies, scent and predators | Custom |
| Aurora nights | How often, what they power (custom); how bright the sky glows (not custom) | Mixed |
| Escape | Which exits, parts, hold-out length, rumour price | Custom, except the map markers switch |
| Meta | Feat numbers and slots (custom); cache slots and what it refuses, charted map (not custom) | Mixed |
| Other plugins | Commands refused in a blizzard; plugins to report as working against Deadfall | Never custom |
| Coma, Integrity, HUD, telemetry | What a death does besides cost days; the list of other plugins allowed on a clean run; where the HUD sits | Never custom |

The two settings most worth knowing: the tier under Run (`auto` plays the highest you have unlocked; a number picks one, and is only custom if it is above that) and the HUD's distance from the top of the screen. If the file cannot be read, Deadfall uses its defaults for that session and leaves your file alone.

## For other plugins

A plugin that calls these is still another plugin: it makes a run custom unless the owner names it in the allowed list.

Call these with `Deadfall.Call("Name", ...)`. They are safe to call at any time and return 0, false or "" when there is no run.

| Call | Returns |
|------|---------|
| `GetRunDay()` | int; 0 when no run is live |
| `GetRunLength()`, `GetTier()` | int; kept after a run ends |
| `GetRunStatus()` | "Active", "Escaped", "Lost", "Endured" or "" |
| `IsRunClean()`, `IsStormActive()`, `IsAuroraActive()` | bool |
| `GetWeather()` | "Clear", "Overcast", "Snow", "Blizzard", "Fog", or "" when no run is live |
| `GetMonumentState(string name)` | "Untouched", "PickedOver", "Stripped" or "" |
| `GetHoldoutsRemaining()` | int |
| `GetKnownExit()` | The exit's name once the players have identified it, "" before |
| `HasFeat(BasePlayer player, string feat)` | bool. Feat names: StormHardened, FireKeeper, Pathfinder, ScavengersEye, Tinkerer, AuroraTouched, Hermit, QuietHands, Ghost, SecondWind, Signaller, Deckhand, Stowaway, Mole, Rocketeer |
| `GetRumourPrice(BasePlayer player)` | Scrap for the next lead, 0 if free, -1 if there is none |
| `BuyRumour(BasePlayer player)` | The lead's text, or "". The caller takes the payment, and only on a non-empty answer. Deadfall announces the lead and marks the map itself. Counts as buying from a trader; at most one every three seconds per player |

Hooks Deadfall fires: `OnDeadfallRunStarted(int tier, int lengthDays)`, `OnDeadfallDayChanged(int day, int lengthDays)`, `OnDeadfallStormStarted()`, `OnDeadfallStormEnded()`, `OnDeadfallAuroraStarted()`, `OnDeadfallAuroraEnded()`, `OnDeadfallMonumentState(string name, string state)`, `OnDeadfallRunEnded(string outcome, int score, bool clean)`.

## What it does not do

- It does not police anything. The server's owner can spawn, edit files or grant feats; the run is simply labelled custom.
- It does not manage blueprints, base decay or upkeep.
- It cannot make the game draw its own aurora, so an aurora night is shown by a much brighter night sky instead, which every player sees on any map. The map's reveal can only be set to sizes the client accepts (128 and up).
- Ghost (a feat) has no effect on the oil rigs' scientists.
- It cannot hide the map from the Rust+ companion app, which shows the whole island whatever the in-game map has charted.
- A run is tied to a wipe. There is no way to start a clean run without one.

## Data

Everything is under `oxide/data/Deadfall`: the current run, the per-player record kept across wipes (`meta.json`: feats, badges, cache contents, keyed by Steam ID), loot and scientist counts, and a telemetry log per run. Deleting `meta.json` resets every player's feats and caches.

## Support

There is none: no Discord, no issue triage. The config is meant to explain itself and this page is meant to cover the rest. The code is MIT licensed; change it as you like.

If Deadfall gave you a good winter, you can buy the author a coffee:

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/lowpoplabs)

## Licence

MIT. See `LICENSE`. By LowPopLabs.
