# Weather effects

This is how **rain and snow** look on the playfield. For which maps get a bout, see [map weather](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-weather). For when it starts, see [weather schedule](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weather-schedule). For night tint, see [lighting effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Lighting-effects).

This page is the overlay.

## What you are looking at

Weather is a **status on the map**, not a target. It paints over the whole **640×427** playfield. Tiles stay [walkable](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability).

| Status | Overlay | Drops |
| --- | --- | ---: |
| **0** | Clear | None |
| **1** | Light rain | **120** |
| **2** | Rain | **300** |
| **3** | Storm rain | **600** |
| **4** | Light snow | **120** |
| **5** | Snow | **300** |
| **6** | Storm snow | **600** |

Rain streaks fall left and down. Snow drifts more slowly. Both use `effect2` frames.

A hall that is fixed day never receives a status. Those interiors stay clear.

## Start and stop

Helbreath starts a bout on a cycling map when a **1 in 300** processor roll hits **13**. It lasts **3 + 1d7** minutes (**4–10**), then clears.

Ordinary months roll rain (**1–3**). December night adds **3**, so the same bout is snow.

`icebound` is always snow. Each tick re-rolls **4–6**. There is no clear sky on that field.

When rain starts, a rain loop can play ([ambient audio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Ambient-audio)). When snow starts, the map music can change ([music](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Music)).

Leaving the map, or a **0** notify, wipes the drops at once.
