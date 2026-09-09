# Death poses

This is how a **body falls**. For the instant, see [death resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution) and [creature death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-death). For a flinch, see [damage poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Damage-poses).

This page is the corpse.

## What you are looking at

Hit Point **0** plays the dying motion, then a corpse on that tile.

| You see | What it is |
| --- | --- |
| Fall | Dying pose. Nearby clients play it |
| Corpse | Dead slot on that square. People can walk onto it |
| **You have died!** | Your two restart / log-out lines. There is no “killed by Name” |
| Empty live target | You are not a swing target. A caster can still target the **dead** tile |

A second death on that body does nothing.

A **3**-tile hunt body (Wyvern, Fire-Wyvern, Abaddon) clears its footprint. It does not keep a one-tile dead slot the same way.

Tom and shop keepers do not fall. A dummy can.

## Facing and linger

The corpse keeps the facing it had. There is no extra roll.

A player corpse stays until **F12 Restart**, **Log Out**, or **Yes** on a [resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection) offer. Restart removes the body and stands you at a pad.

A hunt corpse sits until cleanup ([creature respawn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-respawn)). Only one dead slot per tile.

## Not death

[Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pretend-corpse) uses the same fall. You are still alive. Helbreath stands you on a walk or stop.
