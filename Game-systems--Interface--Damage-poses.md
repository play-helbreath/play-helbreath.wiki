# Damage poses

This is how a **body reacts** to a land. For the number, see [damage resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-resolution). For your own swing, see [combat poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-poses).

Death sits later. This page is the flinch.

## What you are looking at

A land plays a short stagger. The figure does not walk it.

| You see | What it is |
| --- | --- |
| Flinch | Damage pose. About **half a second**. Peace and attack use different stand groups |
| Shove | **Damage-move**. A hit of **40** or more (**60** in a fight zone) can slide the target **one** tile |
| **-NPts** | Float over that body. Death uses **-NPts!** For the letters, see [fonts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fonts). |
| **Critical!** | The client’s label when that field is not a positive number |
| **HP has been decreased by Npoints.** | Extra line on the target after a change of **10** or more |

A miss is **no** target pose. The attacker still plays the swing.

The letters get larger around **12** and again around **40**.

## Facing and repeat

The target keeps the facing it already had. The flinch is not a turn.

A new land restarts the pose. There is no stacked stagger.

After the last frame the body returns to stand (or to a shove tile).

## Interrupt

A knock-back step steals your next click ([attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-cadence)). It does not cut a swing already sent.

**Hold Person** / **Paralysis** still lets a standing target take the flinch.

Dead is the death pose (later), not this flinch.
