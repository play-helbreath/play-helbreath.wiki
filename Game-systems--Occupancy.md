# Tile occupancy

A walkable tile can still be **taken**. Occupancy is a living actor (or a reserved object) on that square. [Walkability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability) is the ground. This page is who is standing on it. For the exact slots and walk check, see [Occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Occupancy).

One **live** occupant fills the tile. You cannot walk onto them. [Click-to-move](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Click-to-move) treats that neighbor as closed and tries a sidestep.

## Who takes a tile

| On the tile | Blocks a walk? |
| --- | --- |
| Another player | Yes |
| A creature or town NPC | Yes |
| You (your own square) | You are already there; that is not a step |
| A corpse, or **Pretend-Corpse** | No. The dead slot is separate |
| Gold or a ground pile | No. Pick it up from a neighbor or the same tile |
| A mineral vein or city flag | Yes in the game, until it is gone. |
| Fire, spikes, a fishing bobber | No. See [walkability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability) |
| An observer (GM watch mode) | No. They do not reserve a tile. Other players never see them — [Visibility](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Visibility) |

Helbreath agrees on the live-versus-dead split.

## One live body

The world keeps a single live owner per tile. When an accepted [walk](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) or [run](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Running) lands, you leave the old tile and take the new one. Nearby players see you occupy the destination.

If two clients try the same empty neighbor, one confirm wins. The other stays put or snaps back.

A structure that is simulated as an NPC (a Crusade construct, a gate guard) uses that same live slot.

## Corpses and Pretend-Corpse

Death moves you from the live slot to the **dead** slot on the same tile. Other people can walk onto a corpse. A second corpse cannot share that dead slot — **Pretend-Corpse** fails if a body is already there, and it also fails if a neighbor is occupied. See [Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pretend-corpse).

Helbreath Pretend-Corpse **clears** your live ownership and marks you dead on that tile, so someone can step onto you.

Standing up (Helbreath stop or walk;

## What occupancy is not

- A wall is not an occupant. The tile was never walkable.
- Being dead or held is not occupancy. You are the one who cannot step.
- Seeing someone on a far tile does not reserve the ground between you.
