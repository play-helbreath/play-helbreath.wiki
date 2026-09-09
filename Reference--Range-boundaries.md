# Range boundaries

A range check may require an exact distance or allow every distance up to a limit.

The count is king-move unless a row says **box**.

## Inclusive reach

Most play: reach **N** means distance **≤ N**.

| Distance | Reach **1** | Reach **2** | Reach **4** |
| ---: | --- | --- | --- |
| **0** (own tile) | Denied (no swing) | Denied | Denied |
| **1** | Allowed | Allowed | Allowed |
| **2** | Denied | Allowed | Allowed |
| **4** | Denied | Denied | Allowed |
| **5** | Denied | Denied | Denied |

There is **no** minimum above **0**. Adjacent is legal for every weapon family, including a bow.

A target on **your** tile has no heading and no swing.

## Exact reach

**Dash** (skill **100**) is not “≤ 2”.

| Target | Dash |
| --- | --- |
| Distance **2** cardinal (2,0) or diagonal (2,2) | Allowed |
| Distance **2** but (2,1) | Denied |
| Distance **1** or **3+** | Denied |

Ordinary `StormBlade` does not dash.

## Window box

Visibility and say use **both** axes:

**|ΔX| ≤ east-west** **and** **|ΔY| ≤ north-south**

| Window | Allowed example | Denied example |
| --- | --- | --- |
| See (**10** × **8**) | (10, 8) | (11, 0) or (0, 9) |
| Say Helbreath (**9** × **6**) | (9, 6) | (10, 0) or (0, 7) |

Spells use the see box. There is no king-move spell range and no “out of range” line.

## What too far does

| Check | Too far |
| --- | --- |
| Ordinary melee | Click [walks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) you in. No “out of range” line |
| World clamp (ordinary type, not bow) | Pose, no injury if **> 1** (`StormBringer` if **> 4**) |
| Super / bow | Super uses its listed reach. Bow uses the see box |
| Give drag | Silent. Confirm at **> 4**: **Too far to give the item.** |
| Audio | King-move **≥ 10** is silent |
| Local chat | They do not get the line |

A target that walked **one** tile off is still followed (`bNearAttack`). Raw power is halved. Two or more tiles off is an empty target.

## Large bodies

Wyvern, Fire-Wyvern, Abaddon, and Gate are still **one target tile**. Ordinary melee may reach **2** when that tile *is* the body. The world does not grow a 3×3 footprint for the swing.

Walls do not clip the see box. They block **steps**, not “can I name that tile.”

## Related reading

[distance](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Distance) · [weapon ranges](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weapon-ranges) · [attack range](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-range)
