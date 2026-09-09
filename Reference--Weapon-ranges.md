# Weapon ranges

Weapon range determines how far away a target can be when the attack connects.

The unit is a Chebyshev tile: **max(|east|,
| north | )**. Inclusive: |
reach **N** means distance **≤ N**. Your own tile is **0** and has no swing. There is no minimum range.

## Families

| Family | Reach | If farther |
| --- | ---: | --- |
| Unarmed, dagger, short sword, ordinary melee | **1** | Click [walks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) you in |
| Ordinary melee vs Wyvern, Fire-Wyvern, Abaddon, Gate | **2** | Walk. Client offers **2**; the world skips the ordinary **1** clamp when the clicked tile *is* that target |
| `StormBringer` (ordinary two-hand, id **845**) | **4** | World clears the type. Pose, no injury |
| `StormBlade` ordinary | **3** client | World still clears ordinary type past **1**. Pose, no injury. Super **5** lands |
| Long-Sword **super** | **3** | Walk. Super types skip the ordinary **1** clamp |
| Fencing **super** | **4** | Walk |
| Axe / Hammer / Staff **super** | **2** | Walk |
| Bow (ordinary or super) | Any target you can still [see](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) | Off-screen is not a target. No melee clamp |
| Dash (skill **100**) | Exact **2** cardinal or **2** diagonal | A step-and-hit. Not a (2,1) knight step. Ordinary `StormBlade` does not dash |

**Super** reach is only offered when that weapon’s skill is **100**, Super Attack is on, and a charge is left. Otherwise the weapon falls back to **1** (or the bow row).

A target that walked **one** tile off is still followed (`bNearAttack`); raw power is halved. Two or more tiles off is an empty target.

The world zeroes an ordinary melee (`wType` not bow, and **< 20**) that arrived farther than **1**, except `StormBringer` farther than **4**. Super (**≥ 20**) and bow skip that clamp.

## Worked cases

| You | Target | Distance | Legal Helbreath? |
| --- | --- | ---: | --- |
| (10,10) | (11,10) | **1** | Yes, every family |
| (10,10) | (11,11) | **1** | Yes (diagonal) |
| (10,10) | (12,10) | **2** | Super axe / dash / large body / bow. Ordinary `StormBlade`: pose, no injury |
| (10,10) | (12,11) | **2** | Super axe / large body / bow. **Not** dash |
| (10,10) | (14,10) | **4** | Fencing super / StormBringer / bow |
| (10,10) | (15,10) | **5** | StormBlade super / bow |
| (10,10) | (10,10) | **0** | No |

## Related reading

[attack range](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-range) · [Range boundaries](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Range-boundaries) · [damage formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Damage-formula)
