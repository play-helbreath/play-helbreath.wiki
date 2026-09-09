# Combat poses

This is how a **body swings or casts**. For the wait, see [attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-cadence) (exact clocks on [attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attack-cadence)) and [casting delay](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-delay) (exact clocks on [magic delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Magic-delays)). For walk frames, see [movement poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Movement-poses).

Spell lights and fields sit later. This page is the figure.

## What you are looking at

Attack mode must be on ([combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-mode)). Peace still spends the swing pose if a swing is sent.

| Pose | What you see |
| --- | --- |
| Unarmed swing | Empty hands. Eight frames at **78 + 12×live** ms. Live **0** is about **0.6** s |
| Melee swing | Weapon out. The **same** eight frames. A heavier effective speed is longer |
| Bow swing | The **same** eight frames at that bow’s live Speed |
| Dash | Mastery-**100** step-and-hit. Longer pose at the same per-frame wait |
| Cast | Empty hands. **Sixteen** frames at **88** ms — about **1.4** s. Nearby clients float **SpellName!** |

Fists, a Dagger, a long sword, and a bow share the player swing. Weapon speed is not this clock.

## Facing

A click swing turns you toward the target first.

The eight compass points are the same as a walk.

## Skills

A pickaxe or Hoe target that is a fight click uses the **swing** pose.

F8 gathering prints **You are using a skill...** That is a lock, not the swing set. [Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pretend-corpse) has its own lie-down.

## Interrupt

Helbreath will not send a walk, a second swing, or another spell until the pose confirm lands. Clicks in that lock are ignored.

**Frozen** and some status nibbles stretch each frame. You wait with the slower figure.

A hit on you does not cut a swing already sent. For cast cancel, see [casting interruption](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-interruption).

Creatures use their own frame times ([creature attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-attack)).
