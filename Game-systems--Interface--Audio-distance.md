# Audio distance

This is **how far** a one-shot clip carries. For the clips, see [sound effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Sound-effects). For left-right, see [stereo positioning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Stereo). Music and the rain loop do **not** use this table.

## What you are looking at

Distance is tiles from the **center of your view** (about your figure) to the source tile. The larger of east or north is the number used. A diagonal is not longer than its longer side.

That number is capped at **10**.

At default **Sound Volume 100**:

| Tiles | What you hear |
| --- | --- |
| **0** (on you) | Full |
| **1–9** | Quieter each step. **9** is still audible |
| **10** or more | **Silent**. The clip is not started |

A source **10** tiles away is treated as 10 and dropped. You do not hear a faint 10.

Lower volume **shrinks** the radius. At **0** even a clip on your tile is silent. **Sound** Off is the same mute.

The number is taken when the clip **starts**. A running play does not get quieter as you walk, and does not get louder if the source walks in.

Two clips at different tiles each use their own distance. They do not share a budget.

## What ignores distance

| Source | Rule |
| --- | --- |
| BGM | Full, no tile |
| Rain **E38** | Full while the bout lasts |
| Most UI ticks (**E14**) | Forced nearby (distance **5**). Always plays at volume 100 |

A hover name is silent at every distance.
