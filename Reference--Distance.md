# Distance

Tile distance determines attack reach, spell targeting, nearby interactions, and other range limits.

The unit is a **tile**. Both ends are actor or object tiles, not pixels.

## King-move (Chebyshev)

Most play uses the larger gap:

**max(|X₂ − X₁|,
| Y₂ − Y₁ | )** |

A diagonal is not longer than its longer side. Your own tile is **0**.

| From (50, 50) | To | Distance |
| --- | --- | ---: |
| Same tile | (50, 50) | **0** |
| Adjacent cardinal | (51, 50) | **1** |
| Adjacent diagonal | (51, 51) | **1** |
| Two east, one north | (52, 49) | **2** |
| Ten east | (60, 50) | **10** |

This is the count for:

- Weapon reach ([weapon ranges](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weapon-ranges))
- Give: drag **8**, confirm **4**
- Audio falloff (capped at **10**)
- Creature notice / leash
- Quest **Range: N block**

Inclusive: reach **N** means distance **≤ N**.

Helbreath agrees on this count.

## Window box

Seeing someone, and hearing unmarked say, use a **rectangle**, not a square.

| Window | East / west | North / south |
| --- | ---: | ---: |
| Live visibility | **10** | **8** |
| Local chat | **9** | **6** |

You can see a figure who is too far to hear say. A target **10** east and **8** south is still in the live window (both axes pass) and is king-move **10**.

## What distance is not

- An angle or a heading ([Direction system](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Direction-system)).
- How many walk commands you will send (pathing can sidestep).
- Pixel distance on the 32×32 ground.

## Related reading

[Coordinate system](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Coordinate-system) · [Direction system](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Direction-system) · [weapon ranges](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weapon-ranges) · [Range boundaries](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Range-boundaries)
