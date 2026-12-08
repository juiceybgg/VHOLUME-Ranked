# VHOLUME Ranked

Ranked matches in a normal VHOLUME lobby: 1v1 or a full lobby, several maps in a row, points on every map by finishing time, and a rating for every player.

**Only the host needs the mod. Players without it join the lobby as usual and play the whole match: they follow it through chat, the pop-ups and the player boxes, and their runs count on the leaderboards like any other run.**

**Still a work in progress.** This is a public test build (0.2.0): things will change, the screenshots below are from test sessions, and some parts are not fully tested yet. It has already been played in an 8 player online lobby. Please report what you find in [Issues](../../issues).

Download: [releases](../../releases) (the zip is under the newest release)

For VHOLUME Steam build <!-- build -->27187938<!-- /build -->, Windows. [Older versions](https://github.com/juiceybgg/VHOLUME-Ranked/releases)

## What a match looks like

The host opens the menu with F10, picks the setup and starts. Everyone is taken to the first map.

1. **Free roam.** On the first map everyone can run around while the match is introduced: the maps in the match, and each player's rating.
2. **Countdown.** Everyone's run is reset and a 5 second countdown runs. GO.
3. **The map.** Run as many times as you like until the clock runs out (10:00 by default). Your best time counts.
4. **Overtime.** A run still going when the clock hits zero may finish. Standing still for more than 3 seconds ends it.
5. **Result.** Points are given out (see below) and the next map loads on its own.
6. **End of the match.** Most points wins. In Open, equal points are split by the better placings across the maps. Everyone's new rating is shown.

### Points

- **1v1:** the fastest time on a map wins 1 point.
- **Open:** every placing scores, on every map. 1st gets 100, last gets 10, and the places in between are spread evenly by how many players are on the map. Equal times share the points, and no time scores 0. So finishing 2nd on every map still adds up.

| Players on the map | Points by place |
|---|---|
| 8 | 100, 87, 74, 61, 49, 36, 23, 10 |
| 4 | 100, 70, 40, 10 |

Anyone can type `!skip` in chat to vote to skip a map. If most of the lobby agrees, a different map replaces it in the same slot, with no points given.

## Players without the mod

They see everything the match needs, through the game's own chat and player boxes.

Chat carries the match, but it is **kept light on purpose, not spammed**:

- **Before a map and after it**, when nobody is mid-run, is when most of the information comes: the setup, everyone's rating, the maps in the match, the countdown, then the results and standings.
- **During a map**, chat only gets what you need: time left now and then, the last 10 seconds, new personal bests, a change of leader, and every so often a short fact about the match.
- **The live numbers** (places, points, best times, gaps) live in the player boxes instead of chat, so they update all the time without filling chat up.

Lines are coloured (headline yellow, names white, details grey), and each one also pops up next to the player boxes.

![Chat during a match](docs/chat.png)

![Pop-up next to the player boxes](docs/popup.png)

The player boxes in the bottom left are a live scoreboard. During a map, the name in each box cycles through the player's name, their place in the match and points, their place on this map with their best time, the gap to the best time, and how many runs they have done. Only the map leader's box keeps the gold best-time line.

![Player boxes](docs/player-boxes.png)

Times and speeds in the boxes stay the game's own. The mod never changes anyone's times and does not mark the session, so runs submit to the leaderboards normally.

## Players with the mod

The host gets the menu, and anyone with the mod also gets the extra boards on screen.

![Match setup](docs/menu.png)

- **Match:** 1v1 or Open (everyone in the lobby).
- **Maps:** 1 to 9 maps, 5 by default.
- **First to majority:** 1v1 ends as soon as someone has won more than half the maps; Open ends once the leader can no longer be caught.
- **Time per map:** 1 to 30 minutes, 10 by default.
- **Map pool:** the main maps, the B-sides or both.
- **Overtime:** let runs in play finish, or stop on the clock.
- **Ban maps:** tick the maps you never want in a match.

![Ban maps](docs/ban-maps.png)

On screen: the match's map list before map 1, the standings before every later map, a side board with the match status, and a result card at the end. Hold F9 for the full scores.

![Before the first map](docs/hud-start.png)

While a match runs, the host's F10 menu has: Complete map, Next map now, Restart map, Skip map and End match.

## Ratings

Everyone starts at 1000. Every map counts as a head-to-head between each pair of players, decided by time (a time beats no time), and the match result adds a little more on top. Your first 5 matches move your rating twice as much, so new players find their level quickly.

Tiers come from the rating: Bronze, Silver, Gold (from 1000), Platinum, Diamond and Master, each with divisions III, II and I.

![Ratings](docs/ratings.png)

The host keeps the ratings table on their own PC. Players who have the mod also keep their own record and bring it with them: when they join another host's match, the host takes whichever copy of their record has more games on it.

## Install

Want this together with my other mods? Use the [VHOLUME Mod Loader](https://github.com/juiceybgg/VHOLUME-Mod-Loader): it installs, updates and removes them for you.

1. Close VHOLUME.
2. Unzip the download anywhere and run `INSTALL.cmd`.

Updating from an older version: just run `INSTALL.cmd` from the new download. Your saved data stays.

It builds the mod with the game's own script compiler and starts the game when it is done. Python is used for one step, and the download already includes it.

- `UPDATE.cmd` after a game update.
- `RESTORE.cmd` takes the mod out again.
- If anything goes wrong: Steam, right-click VHOLUME, Properties, Installed Files, Verify integrity of game files puts the normal game back.

It installs alongside other mods that use the same installer (Shuffle%, GhostView): they are compiled together and each one can be removed on its own. If an older Shuffle% or GhostView installer stops with "both declare ... differently", run `UPDATE.cmd` from this mod instead. It rebuilds all of them.

## Game updated?

Run `UPDATE.cmd`. If that doesn't fix it, check [releases](../../releases) for a new version.

<details>
<summary>No new version yet? Go back to the matching game version</summary>

1. Press Win+R, enter `steam://open/console`.
2. Run the command for your VHOLUME Ranked version from the table and wait for *Depot download complete*. The download lands in `steamapps\content\app_4131730\depot_4131731` inside your Steam folder.
3. Copy the downloaded files over your VHOLUME folder, then run `INSTALL.cmd`.

Steam can update the game again later. Verify integrity of game files gets you back to the latest version.

<!-- versions -->
| VHOLUME Ranked | VHOLUME Steam build | Game updated | Steam console command for that game version |
|---|---|---|---|
| [0.2.0](https://github.com/juiceybgg/VHOLUME-Ranked/releases/tag/v0.2.0) | 27187938 | 2026-12-07 | `download_depot 4131730 4131731 2985679059996029881` |
| [0.1.0](https://github.com/juiceybgg/VHOLUME-Ranked/releases/tag/v0.1.0) | 26877153 | 2026-11-25 | `download_depot 4131730 4131731 3802526547632874139` |

<!-- /versions -->

</details>

## Your data

Everything is in `%LOCALAPPDATA%\VHOLUME\Saved\SaveGames\`:

| File | What it holds |
|---|---|
| `RankedSettings.sav` | the host's match setup and map bans |
| `RankedStats.sav` | the host's ratings table and match history |
| `RankedMe.sav` | your own record (rating, games, wins), the one you bring to other hosts |
| `RankedSession.sav` | the match in progress, so it carries on from map to map |
| `RankedTrace.sav` | a short log, useful when reporting a bug |

The ratings file is sealed: if it is edited by hand, the ratings on that PC are reset and the next match says so in chat.

`RESTORE.cmd` removes the mod but keeps these files.

## Known issues

See [Issues](../../issues). In this test build:

- Records travelling between two players who both have the mod are not tested online yet ([#1](../../issues/1)).
- The lobby browser only shows the host and the map, so a ranked lobby looks like any other lobby ([#2](../../issues/2)).

Changes: [CHANGELOG.md](CHANGELOG.md)
