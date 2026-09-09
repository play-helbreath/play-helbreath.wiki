# Thunder floor

Thunder is a map-wide hazard in the Abaddon realm during [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse). It can strike every player at once, including players on the entrance platform. Keep your Hit Points high and maintain magical protection before entering.

## Why it matters

While the event is on, players in the Abaddon realm can lose a large chunk of Hit Points at once. The start pad does **not** save you.

It is **not** a spell target and **not** a painted box. Killing **Abaddon** does **not** turn it off.

## When it can strike

| Need | Helbreath |
| --- | --- |
| event on | Yes |
| In the Abaddon realm | Yes |
| Named body still up | No |

Every **50** seconds, there is a **1 in 100** chance of a strike. A successful roll affects all players in the realm together.

There is no reliable lightning animation to warn you before a strike.

## What you see

The client prints **no** thunder line. Nearby figures play the damage motion. Your Hit Point bar drops. If the hit kills you, the ordinary death lines print ([death resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution)).

Hold-Person or Paralyze print their vanish.

There is **no** top bar and **no** “safe tile” cue.

## Damage

Helbreath rolls **1d20 + 100** (**101–120**).

**Protection-From-Magic** or **Absolute-Magic-Protect.** halve that integer ([protection effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects)). Defense-Shield, Protection-From-Arrow, and Magic-Resistance do **not**.

Armor absorption, Vitality absorption, Lucky, the Invincible slate, and no-attack tiles do not reduce this damage.

Creatures on the floor are not rolled.

## After a land

| Result | What happens |
| --- | --- |
| You live | Hit Points update. Flinch |
| You die | Empty killer. The bag stays ([item drops on death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)) |
| Hold / Paralyze | An expiration message appears. Whether movement immediately resumes is unconfirmed |
| Pretend-Corpse | Still takes the hit |

The strike does not cause a second death penalty for a player who is already dead.

## How to respond

| Move | What it does |
| --- | --- |
| Leave `abaddon` | You are outside the hazard |
| Keep Protection-From-Magic or Absolute-Magic-Protect. | Half damage for **60** s |
| Stand on **164–172, 166–174** | Nothing. The pad is only no-attack |
| Pretend-Corpse | Nothing |
| Kill the named body | The event, and this hazard, stay on |
| Wait for event end | The clock stops ([closing Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gate-close)) |

You cannot click the strike away. Recall is unavailable in the realm.
