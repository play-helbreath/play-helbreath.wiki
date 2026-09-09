# Casting delay

The wait from an **F7** click to a landed target. For how the figure looks, see [combat poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-poses). Who may start is [magic in combat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-in-combat). What the bar does is [mana costs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs). A hit, a walk, or **Esc** during this wait is [casting interruption](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-interruption). For exact clocks, see [magic delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Magic-delays).

## The phases

| Phase | What you see | How long |
| --- | --- | --- |
| Pick | You click a learned name. The book closes. A wand or empty hands are permitted; remove shields | Instant |
| Pose | The figure plays the cast motion. Nearby clients float **SpellName!** | **Sixteen** frames at **88** ms — about **1.4** seconds |
| Target | The next world click is the target, not a swing | Until you click, or you cancel |
| Resolve | The spell resolves after casting; ordinary spells have no additional listed delay | Instant |

There is no shorter pose for Circle One and no longer pose for Circle Ten. **Magic-Missile** and **Blizzard** use the same motion clock.

Helbreath does not store a second name while the pose plays. Clicks in that lock are ignored. After the motion confirm you may walk again; the target click is still armed until you spend it or cancel it.

## Catalogue Delay

Almost every ordinary name lists **Delay 0**. That column is **not** the pose. It means the target resolves immediately.

**Resurrection** lists **Delay 600**. That is a recast lock on the caster after a land, not a longer animation. For per-name timers, see [spell durations](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-durations). The [resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection) guide explains that cooldown.

## What you cannot do in the pose

Until the world confirms the motion, Helbreath will not send a walk, a swing, or another spell. The command queue is the same idea as the [attack pose](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-cadence): one action at a time.

[Invisibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) drops when the pose is accepted, before the target.
