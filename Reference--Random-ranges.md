# Random ranges

Some random choices use an inclusive range; others exclude the upper limit. The distinction matters when calculating chances or possible locations.

`÷` is integer divide. Each integer in a stated span is treated as equally likely.

## How to read

| Written | Meaning |
| --- | --- |
| **A–B** | Inclusive. **A** and **B** both count |
| **A through B** | The same as **A–B** |
| **0 through N−1** | **N** faces starting at **0**. **N** itself is not a face |
| `1dN` / a roll-page **1–N** | A die. Not this page |

An **A–B** table band is inclusive on both ends. Neighbor bands do not overlap and do not leave a gap (**1–19** then **20–39**).

Always write the low end first.

## Remainder versus inclusive

A remainder pick of **N** faces is **0 through N−1**. That is **N** values. The top of the modulus is **excluded**.

Add a shift **K** to get **K through K + N − 1**. Those **N** values can then be written **A–B**.

An inclusive pick **A–B** has **B − A + 1** faces.

`1dN − 1` is the dice way to write **0 through N−1**. It still belongs on [dice notation](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Dice-notation).

## Invalid widths

A remainder with **N ≤ 0** has no defined face. A one-tile box whose listed east equals its west has width **0** in the game.

A written **A–B** with **A > B** is empty.

Map-wide random uses width **size − 50**. A map **50** tiles across or smaller has no defined dump tile.

## Worked examples

### Create-screen look

Opening Create picks one face in each row. Helbreath agrees on the spans.

| Row | Span | Faces |
| --- | --- | --- |
| Gender | **1–2** | 2 |
| Skin | **1–3** | 3 |
| Haircut | **0–7** | 8 |
| Hair tint | **0–15** | 16 |
| Underwear | **0–7** | 8 |

Helbreath uses a remainder then a shift for gender and skin (`0–1` then **+1**).

### Hunt box

A listed rectangle **W,N–E,S** is stored as left, top, right, bottom.

Helbreath picks

- X: **W through E − 1**
- Y: **N through S − 1**

The listed east and south are **excluded**. `default` Slime **100,80–109,87** is X **100–108**, Y **80–86**.

A 1×1 marker **51,59–51,59** has width **0** on that rule.

Avoid rectangles then test the candidate with **inclusive** edges. `aresden` **76,70–209,219** refuses those borders too.

### Map-wide dump

X is **15** plus **0 through sizeX − 51**: **15 through sizeX − 36**. Y is the same on sizeY. Up to **30** tries, then the create is cancelled.

### Other remainders

| Pick | Span |
| --- | --- |
| Waypoint slot `1d10 − 1` | **0–9** (dice) |
| Ingot extra `1d((Mfg ÷ 2) + 1) − 1` | **0** through **Mfg ÷ 2** (dice) |
| Weather / spark offset | Remainder on a pixel width. Visual only |

## Related reading

[dice notation](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Dice-notation) · [creature spawn placement](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-spawn-placement) · [character appearance](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#appearance)
