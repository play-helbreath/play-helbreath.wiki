# Attack range

Range is how many tiles away a target may be and still be a swing. For exact family numbers, see [weapon ranges](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weapon-ranges). For the shared count, see [Distance](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Distance). For inclusive versus exact, see [Range boundaries](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Range-boundaries). [Target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection) names the target. [Facing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Facing-requirements) is the compass. This page is the distance.

There is no minimum range. An adjacent target is legal for every family, including a bow.

## How distance is counted

Count the larger of the east–west gap and the north–south gap. A neighbor in any of the eight compass points is **1**. A tile two steps east and one north is **2**. Diagonals are not longer.

That is the same “king move” count the walk uses. Your own tile is **0** and has no swing.

Helbreath agrees on the count. They do not agree on which families may use more than **1**.

## Families

| Family | Helbreath reach | Out of reach |
| --- | --- | --- |
| Fists, dagger, short sword, ordinary melee | **1** | The click [walks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) you in |
| Wyvern, Fire Wyvern, Abaddon, Gate | **2** with ordinary melee | Walk |
| Long-sword **super** | **3** (StormBlade super **5**, ordinary StormBlade **3**) | Walk |
| Fencing **super** | **4** | Walk |
| Axe, hammer, or wand **super** | **2** | Walk |
| Storm Bringer (ordinary two-hand) | **4** on the world | Pose with no injury if farther |
| Bow | Any target you can still [see](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) | You cannot click what is off-screen |

A **super** reach is only offered when that weapon’s skill is **100**, Super Attack is on, and you have a charge left. The later melee and bow pages own those charges. Without a super, those weapons fall back to **1** (or the bow row).

The world still checks. Helbreath zeroes an ordinary melee that arrived farther than **1** (Storm Bringer farther than **4**). You can see the pose and get no injury. Super types skip that clamp, so the client reach above is the one that lands.

## What you see

Helbreath does not print an “out of range” line. Too far for that weapon becomes a walk toward the target. In reach, the attack pose plays on that heading.

A target that walked one tile off is still in the game follow range ([target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection)). Two or more tiles off is an empty target: pose, miss, or a [mine](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-skill) if a vein sits there.

## Movement

Walking does not extend reach. You close the gap, then swing.

A mastery-**100** dash can step and hit in one command when the target is a 2-tile diagonal or cardinal. That pose is longer — [attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-cadence). StormBlade does not dash.

[Click-to-move](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Click-to-move) will path you next to a far body. It will not shoot for you.

## What range is not

- **Facing** — a far target is not fixed by turning.
- **Safe-attack** — who takes damage after the target is in reach.
- **Ammunition** — a bow in reach still needs an [arrow](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Bows-and-ammunition).

Stand on a neighbor for the first hunt. Use a bow only when you can see the target and the Helbreath client will fire from there.
