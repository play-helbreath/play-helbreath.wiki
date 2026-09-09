# Crusade collected mana

This is the **city mana pool**. For structures, see [Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures). For who plants a collector, see [Crusade constructor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-constructor). For the overlay, see [Crusade map status](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-map-status). For the collect kind, see [event objective kinds](https://github.com/play-helbreath/play-helbreath/wiki/Events--Objectives). For your blue bar, see [Mana Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mp).

A filled GMG fires [Crusade Grand Magic](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-grand-magic). For the warning, see [Crusade meteor warning and strike](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-meteor).

## The path

Three **Mana Stone** structures land on `middleland` at start. Side is **0**. A stone holds at most **5**.

A finished **Mana Collector** (`MS-Aresden` / `MS-Elvine`) looks in **11×11**. An unfinished marker (`PickAxe` not done) does nothing.

If a stone in that window holds mana, the collector takes up to **3** into **that city’s** game server pool. The collector then plays an attack motion.

About every **4** s the game server ships both city totals through Gate and clears the game server pool. The capital that hosts `aresden` or `elvine` adds the matching total into its city pool.

The home **Grand Magic Generator** drinks that pool. If the city pool is **more than 15**, the drink zeros the pool and adds **1** to GMG stock. Stock above **80** fires. How it fires sits on the later Grand Magic page.

## Whose mana

The pile is the **city**, not a guild. Both cities can collect from the same stone if both have a finished collector in range. The first collector in that tick takes first.

Travelers do not fill a city pool. Help that says **occupy** the stone is wrong. You plant collectors. You do not capture the marker.

## What you see

The client has **no** mana number and **no** GMG charge bar.

You infer from:

| Cue | Meaning |
| --- | --- |
| Collector swing | It took from a stone this tick |
| Overlay **ManaStone** / collector | Where the structures stand ([Crusade map status](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-map-status)) |
| Nearby own collector | Your **Mana Point** can rise in the same **11×11** |
| Later meteor warning | Stock already crossed **80** |

ESG and GMG never appear on the overlay.

## Caps and waste

| Cap | Value |
| --- | --- |
| Stone hold | **5** |
| One collector take | **3**, or whatever is left |
| GMG drink | Need **more than 15**. The whole city pool goes |
| GMG stock to fire | **More than 80** (mana capacity **80**) |

A fat Gate dump still buys only **1** stock if the GMG drinks it in one tick. Leftover **1–15** sits until another dump pushes the pool over **15**.

## Loss and reset

| Event | What happens |
| --- | --- |
| Collector dies | That drain stops. Already shipped mana stays |
| Mana Stone dies | That source is gone. Anyone can target it |
| Enemy hits the GMG | After more than **500** stored hit, stock **−1** |
| Enemy GMG dies | That city stops drinking and firing. It does **not** win |
| Mode end | Structures go ([event cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Cleanup)). New stock GMG starts at **0** stock |
| New event | Strike halls reset. The capital **pool** is not wiped on start or end |

A remaining city mana reserve above **15** can feed the next event's GMG. A server restart clears these reserves.
