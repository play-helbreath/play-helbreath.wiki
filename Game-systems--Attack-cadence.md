# Attack cadence

Cadence is when the next swing may begin. For exact clocks, see [attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attack-cadence). For how the figure looks, see [combat poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-poses). [Target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection) names the target. [Attack range](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-range) is whether it is in reach. This page is the wait.

Your weapon **does** change that wait. Fists and a Dagger share the short live-**0** pose. A heavier listed Speed stretches each frame. For exact live values, see [weapon speeds](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weapon-speeds).

## How long a swing takes

Helbreath plays **eight** attack frames. Each frame waits **78 + (live Speed × 12)** milliseconds. Live **0** is about **0.6** seconds. Live **12** is about **1.8** seconds.

A mastery-**100** dash (step and hit) is a longer pose at the same per-frame wait.

**Frozen** adds a quarter of the base **78** ms to each frame on top of live Speed. The figure looks slower; you wait with it.

The world also refuses damage if two hits arrive closer than **100** milliseconds, and it drops the session if attack stamps arrive closer than about **250** milliseconds. The Helbreath pose keeps you above that floor.

## What is not queued

Helbreath does not store a second target while the pose plays. Clicks during the swing are ignored. Hold the button: when the pose ends, the client reads the tile under the mouse **again** and swings if that target is still legal.

At **five** commands still waiting on the world, Helbreath prints **Network Traffic/Lag. Please wait a moment!** A **sixth** is not sent.

## What interrupts the wait

| Event | Helbreath |
| --- | --- |
| Pose still playing | No new swing |
| Walk or run slide | No new swing until the step ends |
| Knock-back (damage move) | That step is taken instead of your click |
| **Hold Person** / **Paralysis** | A dash is refused. A standing swing can still be sent |
| Dead | No swing |
| Right-click stop | Cancels a waiting target; does not cut a pose already sent |

A [peace](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode) swing still spends the pose. Tab during the wait for the next one.

## What you see

The attack pose is the ready signal. When the figure stands again, the next click or held button can swing.

There is no “cooldown” number on the HUD. Helbreath only extra line is the lag warning above.

## What cadence is not

- **Range** — waiting does not make a far target adjacent.
- **Weapon speed** — the effective speed *is* this wait’s extra **12 ms** per frame. Creature swings use their own frame times.
- **Magic** — a cast has its own wait (later).

Hold the button on a Slime and let the pose finish. That is the honest hunt rhythm.
