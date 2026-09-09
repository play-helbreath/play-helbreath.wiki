# Map day and night

This is which maps follow the world clock. For how the tint looks, see [lighting effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Lighting-effects). For exact hours, see [day and night schedule](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Day-night-schedule). Weather is [map weather](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-weather). For night attack extras, see [unique items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unique-items).

The game server clock is one value for every cycling map:

| Mode | When (Helbreath local time) |
| --- | --- |
| Day (**1**) | After **6** and before **20** |
| Night (**2**) | **20:00–6:00**, any month but December |
| Christmas night (**3**) | **20:00–6:00** in December |

A cycling map gets **TIMECHANGE** when that value flips. A fixed map never does.

## Fixed day (57 maps)

`fixed-dayornight-mode = 1`. The client is told **day** on enter. No weather status is sent. These are interiors, dungeons, barracks, jails, revival rooms, most Apocalypse floors, `GodH`, and `fightzone4`–`8`.

A night bonus (**DarkExecutor**) does **not** apply here. A day bonus (**LightingBlade**) does.

`GodH` is in this set. It is not an always-night map.

## Cycling maps (22)

No flag, or `fixed-dayornight-mode = 0`. They take the game server clock and weather.

| Group | Maps |
| --- | --- |
| Streets and farms | `aresden`, `arefarm`, `elvine`, `elvfarm` |
| Start / island | `default`, `bisle` |
| Contested field | `middleland`, `2ndmiddle` |
| Hunt and unicorn | `huntzone1`–`4`, `areuni`, `elvuni` |
| Heldenian outdoor | `BtField` (**0**), `HRampart` (no flag) |
| Icebound | `icebound` (**0**; snow is weather) |
| Apocalypse outdoor | `procella` |
| Early arenas | `fightzone1`–`3`, `fightzone9` |

`BtField` follows the ordinary clock ([Heldenian realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Heldenian)).

## What you see

Walking from a street into a hall snaps to day. Walking back onto a cycling map restores the game server clock (day, night, or December night).

Creatures on a cycling map can move a little faster or slower with the clock ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)). Fixed interiors do not take that shift from a TIMECHANGE they never receive.
