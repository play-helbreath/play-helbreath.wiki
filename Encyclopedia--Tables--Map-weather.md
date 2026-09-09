# Map weather

This is which maps can rain or snow. For how the overlay looks, see [weather effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Weather-effects). The clock is [map day and night](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-day-night). For hours, see [day and night schedule](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Day-night-schedule). For when a bout starts, see [weather schedule](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weather-schedule). Bow cut, sword chip, and lightning extras stay on their owners.

Weather is a per-map status, not a target. A hall that is fixed day never receives it.

## Who can weather

The same **22** cycling maps that take TIMECHANGE. The **57** fixed-day interiors stay clear.

| Status | What you see |
| --- | ---: |
| **0** | Clear |
| **1–3** | Rain (light → storm) |
| **4–6** | Snow (light → storm) |

Helbreath starts a bout on a cycling map when a **1 in 300** processor roll hits **13**. Duration is **3 + 1d7** minutes (**4–10**). Then it clears.

Ordinary months roll **1–3** (rain). December night (clock mode **3**) adds **3**, so the bout is snow.

## Icebound

`icebound` is always in snow mode. Each tick re-rolls **4–6**. There is no clear sky on that field.

[Icebound](https://github.com/play-helbreath/play-helbreath/wiki/World--Icebound) is still a cycling day/night map. Snow is separate from the clock.

## What weather does

| Effect | Details |
| --- | --- |
| Bow hit-ratio cut (about **−5% / −10% / −25%**) | [Hit ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hit-ratio) |
| Extra sword-type endurance in rain or snow | [Combat durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-durability) |
| Some lightning spells hit harder in rain | [Damage magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-magic) |

Fixed interiors never take those cuts. Walk outside.

The HUD can tint for weather ([gameplay HUD](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Hud)).
