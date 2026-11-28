# MapChooser_s2m

Map voting for CS2 servers as one [Source2Mod](https://source2mod.net) SourcePawn plugin: rock the vote, nominations, the end-of-map vote with extend, and the next map — what SourceMod's mapchooser, rockthevote, nominations and nextmap plugins do, together. The plugin is `map_chooser` (`map_chooser.smx`).

## Install

Drop the release's `addons/source2mod` next to the other Source2Mod files:

- `plugins/map_chooser.smx`
- `translations/map_chooser.phrases.txt`

Then list the maps to vote on in `addons/source2mod/configs/maplists.json` (Source2Mod's map lists):

```json
{
  "mapchooser": { "maps": [ "de_dust2", "de_mirage", "de_inferno", "workshop/3070212801" ] }
}
```

A Workshop map works the same as an installed one: the map change is Source2Mod's. Without a `mapchooser` list the plugin falls back to `default`, then `mapcycle.txt`.

On the first start Source2Mod writes `addons/source2mod/configs/map_chooser/config.json`; a change to it is picked up while the server runs.

| Key | Default | |
|---|---|---|
| `MapList` | `mapchooser` | the list of `maplists.json` to vote on |
| `Vote/Maps` | `5` | maps in a vote, 2-5: nominations first, the rest at random |
| `Vote/Duration` | `20` | seconds a vote stays open |
| `Vote/StartSecondsLeft` | `180` | the end-of-map vote starts this long before `mp_timelimit` runs out |
| `Vote/StartRoundsLeft` | `2` | ... or this many rounds before `mp_maxrounds` |
| `Vote/ExcludeRecent` | `3` | the last maps played are not offered or nominable |
| `Extend/Enabled` | `true` | "Extend this map" in the end-of-map vote |
| `Extend/MaxExtends` | `2` | how often one map can be extended |
| `Extend/Minutes`, `Extend/Rounds` | `10`, `5` | what an extend adds to `mp_timelimit` / `mp_maxrounds` |
| `RockTheVote/Enabled` | `true` | |
| `RockTheVote/Ratio` | `0.6` | share of the players that has to say `rtv` |
| `RockTheVote/MinPlayers` | `1` | no `rtv` with fewer players |
| `RockTheVote/InitialDelay` | `30` | seconds after the map start before `rtv` is allowed |
| `RockTheVote/ChangeTime` | `round_end` | when the map changes once `rtv` passed: `instant`, `round_end` or `map_end` |
| `Nominations/Enabled` | `true` | |

## Commands

Each is a console command and a chat command (`!rtv`, `/rtv`).

| Command | | Permission |
|---|---|---|
| `rtv`, `rockthevote` | ask for another map; once enough players do, the vote runs (or the map already picked is changed to) | |
| `nominate [map]` | put a map into the next vote: a name or part of one, or a menu without one. One nomination a player; a new one replaces it | |
| `nextmap` | the next map, once the vote has picked it | |
| `timeleft` | time and rounds left on this map | |
| `mapvote` | start a map vote now | `mapchooser.vote` |
| `setnextmap <map>` | set the next map | `mapchooser.setnextmap` |

Permissions are Source2Mod's (`configs/permissions.json`); the server console may run everything.

## How it decides

- The end-of-map vote opens on its own when the match gets close to `mp_timelimit` or `mp_maxrounds` (not in warmup). Every player gets the vote as a center menu; bots neither vote nor count.
- The most votes win. A tie is drawn among the tied maps, and a vote nobody took part in draws among its maps. The winner becomes the next map (`nextlevel`), so the game moves to it when the match ends.
- "Extend this map" adds `Extend/Minutes` to `mp_timelimit` (and `Extend/Rounds` to `mp_maxrounds`, when the match has a round limit); the vote comes around again later. An `rtv` vote has no Extend.
- A player who leaves takes their nomination and their `rtv` with them.
- Votes, results and extends are logged (`[MapChooser] Map vote ...`).

## Build

Against the Source2Mod SDK (`SOURCE2MOD_SDK`), same as the other Source2Mod plugins:

```bash
export SOURCE2MOD_SDK=/path/to/source2mod-sdk
# CMake
cmake -S . -B build -G Ninja && cmake --build build
# AMBuild (what the CI uses)
mkdir build && cd build && python ../configure.py && ambuild
```

The include set and spcomp come from the SDK (`SPCOMP` overrides spcomp). The plugin lands in `build/addons/source2mod/plugins/map_chooser.smx`, the phrases next to it in `translations/`.

A line appended to `pushbuild.txt` on `main` makes the CI cut the next tag and publish the release (one archive: a `.smx` is the same on Linux and Windows).

## Translations

`translations/map_chooser.phrases.txt` has every language of the core's `configs/languages.cfg` — the 32 SourceMod shipped for CS:GO, English and Czech included — in that one file. A language of your own goes next to them in each phrase; a phrase it lacks falls back to English.

## License

GPLv3, with the same linking exception as Source2Mod. See `LICENSE`.
