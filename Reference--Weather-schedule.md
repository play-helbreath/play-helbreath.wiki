# Weather schedule

Eligible maps can begin or end rain and snow as their weather cycle advances.

Weather is a **per-map status**. It is not night tint.

## Units

| Field | Value |
| --- | --- |
| Sample | Every **> 20** s |
| Start roll | **1–300**. A **13** starts a bout |
| Duration | **3 + 1d7** minutes (**4–10**). Strictly after that, it clears |
| Status | **0** clear. **1–3** rain. **4–6** snow |

Each cycling map rolls **alone**. Aresden can rain while Elvine is clear.

A fixed-day hall never enters this processor. Those interiors stay **0**.

## How a bout starts

The map must already be **clear**. Then the **20** s pulse rolls **1–300**. Only **13** starts weather.

| Clock | What is rolled |
| --- | --- |
| Ordinary months | **1d3** rain (**1–3**) |
| December **and** game server night **3** | That **1d3** plus **3** → snow (**4–6**) |

Ordinary random bouts are rain; the December nighttime condition can select snow.

An existing rain bout does **not** become snow when the clock flips. Only the **next** start reads the month.

## How a bout ends

`(now − start) > duration`. Status becomes **0**. People on that map get **WHETHERCHANGE**.

The next **20** s pulse may start a new bout.

Leaving the map wipes **your** drops at once. The map status stays until it expires.

A process restart clears every bout.

## Icebound

`icebound` is **fixed-snow**. Every **20** s tick re-rolls **4–6** and resets the **4–10** min clock. There is no clear sky on that field.

Day and night still cycle there. Snow is not the lighting clock ([day and night schedule](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Day-night-schedule)).

## Events and commands

Crusade, Heldenian, and Apocalypse do **not** pause this processor. A cycling battlefield can still rain.

A GM can set a type and a duration on every clear cycling map. The next **20** s sample still expires that bout when its clock ends.

A dated **2007-12-25** marker once forced snow on every loaded map. It does not fire now.

## What weather times

| Effect | Details |
| --- | --- |
| Bow hit-ratio cut | [Hit ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hit-ratio) |
| Extra sword-type endurance | [Combat durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-durability) |
| Some lightning names hit harder | [Damage magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-magic) |
| Fire fields last shorter | [Field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic) |

Those extras use the **current** status. They are not a second clock.

## Related reading

[map weather](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-weather) · [weather effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Weather-effects) · [simulation cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Simulation-cadence)
