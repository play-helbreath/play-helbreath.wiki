# Ambient audio

This is a **loop that stays on** while a place or weather holds. For music, see [music](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Music). For one-shot hits, see [sound effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Sound-effects). For how far a source carries, see [audio distance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Audio-distance).

For rain look, see [weather effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Weather-effects). For which maps can weather, see [map weather](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-weather).

## What you are looking at

Helbreath has **one** ambient bed: rain sound **E38** (`sounds\E38.wav`). It loops for the whole rain bout.

There is **no** per-map wind, hall hum, or water loop in map-info. Identity for a map is the BGM file, not an ambient row.

| Bed | When it runs | When it stops |
| --- | --- | --- |
| Rain **E38** | Weather status **1–3** starts, and **Sound** is On | Clear (**0**), snow (**4–6**), **Sound** Off, map leave, connection lost, quit |
| Snow | **No** loop | — |
| Clear / halls | **No** loop | — |
| Music | Separate. See [music](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Music) | Music Off |

Icebound always snows, so it never starts **E38**. A fixed-day hall never weathers, so it never starts **E38** either.

Rain intensity (**1 / 2 / 3**) changes how many drops you see. It does **not** pick a louder file. The same **E38** loops for all three.

## Overlap and mute

**E38** and BGM can run together. Sound Off stops the rain loop and leaves the track. Music Off stops the track and leaves the rain.

A new rain bout after clear starts **E38** again. Walking from a wet field into a dry hall stops it with the weather wipe.

There is no second ambient channel. A shop, smith, or dungeon does not add a room tone on top.
