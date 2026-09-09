# Occupancy

Tile occupancy determines whether a character, creature, or object blocks movement onto a tile.

A wall is not an occupant. A person on open dirt is.

## Two slots

Each tile has at most **one live** owner and **one dead** owner.

| Slot | Who | Blocks a walk? |
| --- | --- | --- |
| **Live** | A standing player, NPC, creature, or construct | **Yes** |
| **Dead** | A corpse or [Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pretend-corpse) | **No** |

A second live body cannot share the tile. A second dead body **overwrites** the dead handle. Pretend-Corpse refuses if that slot is already full.

## What does not take a slot

| On the tile | Occupancy? |
| --- | --- |
| You, already there | That is your tile, not a step |
| Ground piles | No. Helbreath keeps up to **12**; a 13th drop deletes the oldest. |
| Fire, ice, poison, spikes, fish | No. They can still hurt |
| [Observer](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Visibility) | No. Never placed |
| Teleport / stair | No. The tile stays walkable |

Wyvern, Fire-Wyvern, Abaddon, and Gate are still **one** live tile. The world does not grow a 3×3 footprint.

## Walk check

A target is accepted only if **all** of these pass:

1. Play rim: **20 ≤ X < width − 20** and the same for Y
2. No **live** owner
3. File walkable bit on
4. Temporary lock on (minerals and city flags set this **off**)

[Hold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) then refuses the step even if the target is free. You still own your current tile.

Order among two empty target clicks: the first **confirm** writes the live slot. The second sees an owner and snaps back. Nearby players never see the refused body occupy that square.

## Place and release

| Event | Live | Dead |
| --- | --- | --- |
| Accepted walk / run | Leave the old tile. Take the target | Cleared if you were the dead handle on the old tile |
| Death | Cleared | Set on **this** tile |
| Pretend-Corpse | Cleared | Set on **this** tile |
| Stand (stop / walk) | Take **this** tile | Cleared |
| Logout / map leave | Cleared | Cleared |
| Observer enter | Never written | Never written |
| Mineral / flag gone | — | Temp lock turns **on** again |

Stand onto a tile that already has a live owner: Helbreath **drops the session**.

A [map transition](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions) clears the old map, then places you on the target if you are not an observer.

## Temporary locks

`mineral1`, `mineral2`, and planted city flags close the tile until they go. For types, see [dynamic objects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects). Only **one** dynamic object sits on a tile; a second place is skipped.

Fire and spikes do **not** use this lock.

## Related reading

[walkability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability) · [tile occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) · [movement rejection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Movement-rejection)
