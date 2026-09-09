# Map music

This is which track plays on each map. For when a loop starts or stops, see [music](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Music). **F12** **Music** and volume stay on the [system menu](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--System-menu). Weather is [map weather](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-weather).

The client picks a file from the **map name** (the 10-character name on enter). It does not use the `map-location` town label. The same file is not restarted.

There is no per-map ambient loop in map-info.

## How the client picks a track

First match wins. Names are the hosted map names.

| Match | File | Maps |
| --- | --- | --- |
| `aresden` (7) | `aresden.wav` | `aresden`, `aresdend1` |
| `elvine` (6) | `elvine.wav` | `elvine`, `elvined1` |
| `dglv` | `dungeon.wav` | `dglv2`, `dglv3`, `dglv4` |
| `middled1` | `dungeon.wav` | `middled1n`, `middled1x` |
| `middleland` (10) | `middleland.wav` | `middleland` |
| `druncncity` | `druncncity.wav` | `druncncity` |
| `inferniaA` / `inferniaB` | `middleland.wav` | `inferniaA`, `inferniaB` |
| `maze` | `dungeon.wav` | `maze` |
| `abaddon` | `abaddon.wav` | `abaddon` |
| anything else | `MainTm.wav` | the other **64** maps |

`arefarm` is not `aresden`. `elvfarm` is not `elvine`. `2ndmiddle` is not `middleland`. Those three play **MainTm**.

City dungeon stairs keep city music: `aresdend1` and `elvined1` match the city prefix.

The Infernia floors reuse the Middleland field track. Their town labels (`interniaA` / `interniaB`) are not the match string.

## Maps that play MainTm

**64** hosted maps. Grouped by kind:

| Kind | Maps |
| --- | --- |
| Farms | `arefarm`, `elvfarm` |
| Civic halls | `cityhall_1`/`_2`, `gldhall_1`/`_2`, `CmdHall_1`/`_2`, `gshop_1`/`_1f`/`_2`/`_2f`, `bsmith_1`/`_1f`/`_2`/`_2f`, `wrhus_1`/`_1f`/`_2`/`_2f`, `arewrhus`, `elvwrhus`, `cath_1`/`_2`, `wzdtwr_1`/`_2` |
| Barracks and jail | `arebrk11`/`12`/`21`/`22`, `elvbrk11`/`12`/`21`/`22`, `arejail`, `elvjail` |
| Hunt and unicorn | `huntzone1`–`4`, `areuni`, `elvuni` |
| Second field | `2ndmiddle` |
| Start / island | `default`, `bisle` |
| Heldenian | `BtField`, `HRampart`, `GodH` |
| Icebound / storm | `icebound`, `procella` |
| Arenas | `fightzone1`–`9` |
| Tower of Hell | `toh1`, `toh2`, `toh3` |
| Revival | `resurr1`, `resurr2` |

## When the track changes

Helbreath starts BGM on world enter, when you turn **Music** on, and when snow begins (status **4–6**). Walking to a map that uses the same file keeps the current loop.

**Sound Off** does **not** stop BGM. Rain and the one-shot banks follow **Sound**. **Music Off** stops the loop.

Files live under `music\` (`aresden.wav`, `MainTm.wav`, …). The standalone asset tree used here catalogs the names; the `.wav` bodies are not in git.

## Christmas carol

December night (clock mode **3**) can set the Christmas flag. If that flag is on **and** weather is snow (**≥ 4**), the track is `Carol.wav` instead of the table above.

Snow start re-picks BGM, so a December-night shower that turns to snow can swap in the carol. A fixed-day hall never weathers, so it does not keep `Carol.wav` after you step inside.

[Icebound](https://github.com/play-helbreath/play-helbreath/wiki/World--Icebound) always snows and follows the clock, so December night there is the carol.

## Ambient audio

Map-info has no ambient-loop row. Identity is the BGM file. For the rain loop, see [ambient audio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Ambient-audio).

Rain (status **1–3**) loops effect sound **E38** while the bout lasts. Snow does not loop that file. Clear weather stops it.

Character, magic, and other effect banks (`C*.wav` / `M*.wav` / `E*.wav`) are one-shots from actions, not a map bed.
