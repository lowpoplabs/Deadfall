# Changelog

All notable changes to Deadfall are recorded here. Format follows Keep a Changelog; versions follow SemVer.

## [1.0.0] - 2026-12-12

### Added
- A chat line on joining says how to open the menu.
- Vehicle sellers (helicopters, boats, horses) and gambling (wheel, slot machines, card tables) are shut while the trader rules run. A config switch turns this off.
- A Cache button on the Leads, Feats, Journal and Badges panel opens the legacy cache, as `/cache` does.
- Leads page: `/leads` now opens a screen beside Feats, Journal and Badges that keeps every clue and part location the run has given, in the words it was told in, with a button to buy the next rumour at the trader hub.
- Run engine: one winter run per wipe with four tiers (First Snow, Hard Frost, Deep Winter, Dead of Winter), ending Escaped, Lost or Endured, with a score and a journal entry kept across wipes.
- Winter clock that counts in-game time only while a player is online and ignores admin time changes.
- Coma: a death costs run days instead of ending the run; player-placed fires go out, stored food ages and the player wakes hungry and thirsty. A death after the final day ends the run.
- Clean and custom runs: conflicting plugins, admin item spawning or teleporting, noclip, god mode and debug commands label a run custom, with the reason recorded.
- One-line HUD (day, tier, clean or custom) and the `/deadfall` chat command.
- Admin console commands: `deadfall.status`, `deadfall.selftest`, and `deadfall.debug.advance`, `end`, `newrun`, `presence`, `dump`, `weather`, `stage`.
- Run telemetry written to `oxide/data/Deadfall/telemetry-<wipe>.jsonl`.
- Offline run simulator (`tests/Deadfall.Sim`) and unit tests for the rules.
- Climate profiles: each run rolls Deep Freeze, Storm Season, Heavy Fog or False Thaw, which sets how cold the winter gets and how often storms and fog arrive.
- Scheduled weather: snow, blizzards, fog and overcast fronts planned for the whole run, with the worst blizzard across the final day. The schedule survives restarts and moves on during a coma.
- Forecast on the HUD that is sometimes wrong by design: timing can be off, and distant fronts can be missed or misjudged.
- Cold that deepens through the run and keeps dropping after the final day. Storms, wind and night make it worse; a roof, being indoors, cold-weather clothing and a fire each reduce it. Sleeping players are not affected.
- HUD second line with the feels-like temperature, shelter state and forecast; chat notices when a blizzard starts and ends.
- `deadfall.debug.weather` now forces blizzard, snow, fog, overcast or clear, switches the climate profile, or returns to the schedule; `deadfall.debug.stage` has storm, fog, coldnight, shelter and fogofwar scenes.
- Journal entries record the climate profile, storms ridden out and the coldest temperature felt outdoors.
- Finite monument loot: crates and barrels at monuments, in tunnels and in underwater labs do not come back once taken. Each place is tracked as Untouched, Picked Over or Stripped, and the count survives restarts.
- Higher tiers start the run with less loot (85%, 70% and 55% of normal on tiers 2 to 4).
- Roadside barrels, junkpiles and dive sites respawn eight times slower and stop coming back on run day 20.
- Recyclers and monument keycard and fuse circuits have no power. Hit a dead recycler with a hammer while carrying 2 gears, 1 sheet metal and 20 low grade fuel to repair it for about 40 cycles. Hit a monument fuse box with a hammer while carrying a battery to power that monument for a few minutes.
- Trader hub: only Outpost trades. Its stock returns every three run days until two thirds of the way through the run, prices rise to double by the final day, and it shuts during blizzards. Every other NPC vending machine is shut.
- Airdrops and cargo ship passes are rare and scheduled by the run (3 and 2 on tier 1). Airdrops are announced with a map square, land away from players and never fly into a blizzard. Patrol helicopter, Bradley, Chinook and the other scheduled events are off.
- On the top tier, guns cannot be researched or unlocked in the tech tree.
- `deadfall.debug.power`, `deadfall.debug.loot` and `deadfall.debug.recycler` commands; three scarcity checks in the self-test.
- Simulator: `--scarcity` writes a daily timeline of roadside share, trader price, restocks, airdrops, cargo passes and monument states.
- Finite scientists: a run starts with a budget of holdouts at the larger monuments (40, 45, 50 and 60 on tiers 1 to 4, where the map normally holds about 90). A killed scientist stays dead, through restarts too. Tunnel and underwater-lab dwellers start at a quarter of normal. Junkpile scientists are removed; Outpost and Bandit Camp guards are untouched.
- Notes: about one scientist body in three carries a note with something true on it, such as a monument nobody has looted, the day of the next supply flight or trader delivery, the weather ahead, or the next aurora.
- Scent: carrying raw meat or bleeding draws predators from up to 80 m, further in a blizzard or under an aurora. Wolves close in and attack; bears and big cats come to look first. The HUD says when you smell of blood.
- Aurora nights: on about one run day in eight, from day 3 and never on a storm night, every recycler and monument circuit has power from nightfall to dawn, the night sky glows (a brightness override every client shows, on any map) and is cleared of cloud, and the animals are bold. Config can add a patrol helicopter.
- `deadfall.debug.aurora`, `deadfall.debug.scent` and `deadfall.debug.holdouts` commands; `aurora`, `wolves`, `holdouts` and `monument` stage scenes; two more self-test checks.
- Journal entries record auroras seen and holdouts killed.
- Escape: every run rolls one of five ways off the island (Radio Rescue, Last Boat, Cargo Ship, Tunnels, and from tier 3 Launch Site), using only monuments the map has and never the same exit twice running.
- Leads: three clues identify the exit and further leads say which monument holds each of its three to five parts. Leads come from notes on scientists' bodies, from the trader hub (`/rumour`, for scrap, dearer each time) and from the radio on aurora nights. If nobody has worked it out two thirds of the way through, a broadcast names the exit.
- Parts are found by opening a red toolbox at the monument a lead names. A part belongs to the whole team once found and cannot be lost. The Leads page lists what is known; known places are marked on the map.
- The final step: fit the parts at the exit, power it with an aurora or a battery, then hold out for five to ten minutes (by tier and exit) while a helicopter comes, a door opens or the ship gets under way. Last Boat has no timer: fuel the tugboat and sail it off the map before the sea freezes at the end of the final day. A death or a server restart during the final step sends it back to ready with every part still fitted.
- Escaping ends the run with a score that counts the days left on the clock; a clean escape unlocks the next tier. The journal records the exit, the day of escape, where the leads came from and who got out.
- HUD third line for the escape (clues, parts, hold-out countdown).
- `deadfall.debug.exit`, `lead`, `part`, `final` and `use` commands; `stash`, `exit` and `holdout` scenes for `deadfall.debug.stage`; two escape checks in the self-test; `--escapes` in the simulator.
- Feats: fifteen small perks earned on clean runs and kept for good, per player. Ten come from play (hours in blizzards, recyclers repaired, monuments charted and so on) and one from the first clean escape by each exit. A run uses two, chosen with `/feats` during a player's first run day and then locked.
- Badges for notable runs (no deaths, every holdout cleared, nothing bought, each tier, every exit, a whole map charted, a winter endured).
- `/journal`: past runs with tier, outcome, exit, days, deaths, score and feats used, plus a badges page. `deadfall.journal` prints the same for an admin.
- Legacy cache: `/cache` opens six slots at any time. Whatever is in them when the map wipes is hidden in a mining crate at a quiet monument on the next map, with a message and a map marker for its owner. Guns, ammunition and explosives are refused.
- Charted map: the game's fog-of-war map is on during a run, and each monument the team has walked into gets a marker coloured by how much loot is left.
- The journal records the longest trek in one run day and the monuments visited; each player keeps a best score and fastest escape per tier.
- `deadfall.debug.feat` and `deadfall.debug.cache` commands; `feats` and `journal` scenes; two meta checks in the self-test; `--career` in the simulator.
- Public API for other plugins: the run's day, length, tier, status and integrity; storm, weather and aurora; a monument's loot state; holdouts remaining; the exit once it is known; whether a player has a feat slotted; and `GetRumourPrice` / `BuyRumour` for a trader plugin to sell Deadfall's leads. Eight `OnDeadfall...` hooks for run, day, storm, aurora and monument changes.
- Commands refused to players during a blizzard (config; Island Taxi's booking confirmation by default).
- `/rumour` also works at a RustQuests quest shop when RustQuests is loaded.
- Plugins that change the same things Deadfall controls are named in the log and in `deadfall.status`.
- README and MIT licence.

### Changed
- `/deadfall` opens the menu. It used to print one line that the HUD already shows.
- Clean runs and other plugins: any loaded plugin not named in the config's allowed list now makes a run custom. This replaces the lists of known conflicting and sanctioned plugins; the allowed list ships empty and is meant for admin tools.
- The Tunnels hold-out is shorter: 210, 240, 270 and 300 seconds by tier, down from 300 to 480.
- Config has new `Inhabitants` and `Aurora nights` sections. Changing their numbers or switches makes runs custom.
- Config has a new `Scarcity` section. Changing its numbers or switches makes runs custom.
- Puzzle rooms still reset their doors, fuses and guards during a run, but the reset no longer touches their crates.
- When a run ends, loot, power, traders and events go back to normal until the next wipe.
- Config has a new `Climate` section. Changing its cold or forecast numbers, or turning weather or cold off, makes runs custom; choosing which profiles can be rolled does not.
- The HUD now sits below the compass; a new config value sets its distance from the top of the screen.
- Fog fronts and blizzards now close visibility in with ground fog. Fog previously only darkened the sky.
- The HUD feels-like temperature includes the effect of teas.
- `deadfall.debug.stage fogofwar` takes a reveal size and defaults to 128, half the game's default.

### Fixed
- A map with no Outpost (an all-arctic map has none) left the run with no trader, nowhere to buy a rumour and a failed self-test. The hub now falls back to the place with the most trader machines, and says so in the log.
- Polar bears were left out of the scent and aurora pass: the game does not class them as bears.
- Radio Rescue: the pickup point is now chosen with nothing standing over it (trees, masts, cliffs), and the rescue helicopter cannot be damaged (one flew into a radio mast and crashed).
- `/cache` opens: the panel is shown half a second after the command, because one opened while the chat box is closing shuts at once.
- Escaping through the Tunnels or from the Launch Site now ends like the other exits: you wake at your bed or bag instead of being left standing at the exit.
- An escaper with no bed or bag wakes beside a trader at the hub instead of at a random spawn.
- The Last Boat tugboat's fuel tank and cupboard are no longer left behind, without the boat, by a server restart; leftovers from earlier versions are removed on load.
- A player joining after a restart that interrupted the final step is told it has to be started again.
- An aurora no longer ends when the server restarts during it and the game's time of day comes back earlier than dusk: it waits for dark and carries on.
- Config lists (climate profiles, plugin and command lists) no longer grow on every load; affected files are repaired on load.
- A lapsed tea no longer leaves its temperature change behind.
