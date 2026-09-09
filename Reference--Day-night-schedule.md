# Day and night schedule

The day-and-night cycle changes outdoor lighting and affects rules that depend on the time of day.

The clock is the **server’s local civil hour**. It is not the hall tint.

## Units

| Field | Value |
| --- | --- |
| Sample | Every **> 50** s |
| Basis | Local `hour` and `month` |
| Day (**1**) | Hour **6–19** |
| Night (**2**) | Hour **20–5**, any month but December |
| Christmas night (**3**) | Hour **20–5** in **December** |

The live tick uses `hour < 6` for night. Day begins at **6:00**. The game’s boot sample once used `hour ≤ 6` until the first **50** s pulse.

## Phases

| Mode | What you see | Weather hook |
| --- | --- | --- |
| **1** Day | Ordinary colors | Rain can start on a cycling map |
| **2** Night | Dimmer field. Same night degree as **3** | Ordinary rain / snow |
| **3** Christmas night | The **same** night tint | December snow preference |

[Visibility](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Visibility) does **not** shrink at night.

A GM can force **1**, **2**, or **3**. The next **50** s sample writes local time again.

## Map differences

One game server clock. Two ways to **show** it:

| Map | On enter | On TIMECHANGE |
| --- | --- | --- |
| Cycling (**22**) | The game server mode | You get **TIMECHANGE** |
| Fixed day (**57**) | Always told **day (1)**. No weather byte | You get **nothing** |

Walking into a hall snaps the tint to day. Walking back onto a street restores the game server mode.

`GodH` is fixed day. `icebound` cycles; its snow is weather, not this clock.

For the map list, see [map day and night](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-day-night).

## Gameplay

Bonuses read the **game server** mode, not the hall tint.

| Item | When the extra lands |
| --- | --- |
| **DarkExecutor** | Shard mode **2** only. Christmas night **3** does **not** count |
| **LightingBlade** | Shard mode **1** only |

On a fixed-day dungeon at 22:00 you see day. The game server is still night, so neither bonus is on.

Creatures on a cycling map can shave action time with the clock, never below **600** ms ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)). A fixed map never receives TIMECHANGE, so it does not take that shift from this pulse.

For rain and snow, see [weather schedule](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weather-schedule). They do not flip this mode.

## Related reading

[map day and night](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-day-night) · [lighting effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Lighting-effects) · [simulation cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Simulation-cadence)
