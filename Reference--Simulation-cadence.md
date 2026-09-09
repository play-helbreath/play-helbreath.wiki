# Simulation cadence

Game actions and recurring effects advance on several different clocks. For a swing wait, see [attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attack-cadence). For bar raises, see [HP](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-regeneration), [MP](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Mp-regeneration), and [SP](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-regeneration) regeneration.

The unit is **milliseconds**. There is no single shared tick number for every rule.

## Two families

| Family | How it advances | Examples |
| --- | --- | --- |
| **Elapsed clock** | `now − last > N` ms. Fires once, then `last` is reset | Hunger **60** s, HP **15** s, MP **20** s, SP **10** s, poison **12** s, exp stock **10** s |
| **Pulse counter** | Integer **−1** (or **−3**) on a fixed pulse | Shut-up, [Rating](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rating) wait (**−1** / **3** s), special-ability ready (**−3** / **3** s) |

An elapsed clock can be a few seconds late. The world only **samples** player vitals on the **3-second** pulse. A 15 s HP wait therefore lands on the next sample after 15 s, not on an exact frame.

`>` is used, not `≥`. A wait of **N** ms means more than **N**.

## The 300 ms pulse

The world wakes about every **300** ms and, in this order:

1. Creatures think and move
2. Queued commands (walks, swings, casts) are applied
3. Short delay events run

Then the slower gates are tested against the same `now`:

| About every | What runs |
| --- | --- |
| **600** ms | Creature generators |
| **1** s | Longer delay events |
| **3** s | Vitals and countdown checks |
| **4** s | Fish |
| **10** s | Map-sector aging, mineral veins |
| **20** s | [Weather](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weather-schedule) |
| **50** s | Day / night, thunder, [event starters](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Event-schedule-timing) |
| **2** h | Fight-zone reserve reset |

Your click is **not** a tick. The world applies it on the next command pass. Two changes in one pulse use that fixed order: creatures, then your action, then delays, then the slower gates in the table.

A late pulse does not skip an elapsed clock. If 15 s already passed, the next vitals sample still raises HP once.
